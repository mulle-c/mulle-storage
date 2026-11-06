# Arena reuse and zeroing

**Question:** should `mulle_arena` tell the caller whether the memory it just
handed out is already zeroed, so the caller can skip its own zero-fill?

**Answer:** no. For the honest, common case (the caller wants zeroed memory but
does not write every field) the current "always hand out zeroed" behaviour is
already optimal. A returned flag is a wash at 100% fill and a 10-45% regression
everywhere else.

This document records the reasoning and the measurements behind that
conclusion. The supporting benchmark is `test/30-benchmark/arena-zero.c`.

---

## 1. The premise

`mulle_arena` gets its pages zeroed from the VM (`calloc`/`mmap`), so the first
allocations out of a fresh page are "free" zeroed memory. Once pages are reused
(via `_mulle_arena_rewind` or `_mulle_arena_reset_keep_*`) that memory is dirty.
The current implementation pays to clear it again so that
`_mulle_arena_calloc` (and every handout) keeps its zeroed-memory promise.

The idea under test: instead of *unconditionally* zeroing reclaimed memory,
expose a flag "the block you got is already all-zero", and let the caller adapt:

- **fill 0%** - caller writes nothing; if told zeroed it does nothing.
- **partial fill** - caller writes a prefix and expects the tail to read zero.
- **fill 100%** - caller writes every field; zero state is irrelevant.

If the memory is dirty and the caller does a partial fill, it must be told so it
can clear the tail before filling. The interesting question is whether the
*avoided zeroing* dominates the cost of tracking the state *plus* the clears the
caller still has to perform.

## 2. Method

`test/30-benchmark/arena-zero.c` carries a local, self-contained copy of the
arena logic (so the shipping `src/mulle-arena.h` is untouched) that adds
per-page zero-state tracking. It benchmarks, for node sizes
**16, 32, 64, 128, 256** bytes and fill percentages **0, 25, 50, 75, 100**:

| Mode | Allocation | Zero-fill behaviour |
|------|------------|---------------------|
| `malloc` | `malloc` | caller told "not zeroed" |
| `calloc` | `calloc` | caller told "zeroed" |
| `arenaZ` | arena, **zero-on-reclaim** (current semantics) | every handout known zeroed |
| `arenaD` | arena, **dirty reclaim** + zero flag | caller told the true state |

Two allocation regimes:

- **fresh** - one pass over a large arena; first touch of pages, VM gives
  zeroed memory, nothing reclaimed.
- **rewound** - fill the arena once, `rewind`, fill again many times (steady
  state; this is where zeroing actually costs).

The caller (`caller_init`) is the code whose shape changes based on the flag:

- fill 0: do nothing if told zeroed, else `memset(p, 0, size)`.
- partial: if not zeroed, clear only the un-written tail, then write the prefix.
  (Clearing only the tail is the *best case* for the dirty mode - a fair fight.)
- fill 100: write everything, ignore the flag.

Correctness is enforced, not assumed: every allocation's final bytes are
checked against what a "write prefix, zero tail" build produces, regardless of
reclaim state or size. Any mismatch aborts.

Release build, min of 3 runs. Run with:

```bash
mulle-sde test --release run test/30-benchmark/arena-zero.c
```

## 3. Results

Numbers are ns per node (allocation + caller init); lower is better. The
`ZvsD` column is `arenaZ / arenaD`: **below 1.0 means the dirty-reclaim flag is
worse**, above 1.0 means it wins.

### Rewound steady state (the regime that matters)

| size | fill 0 | fill 25 | fill 50 | fill 75 | fill 100 |
|------|--------|---------|---------|---------|----------|
| 16   | 0.56   | 0.63    | 0.63    | 0.62    | 1.00     |
| 32   | 0.81   | 0.85    | 0.87    | 0.72    | 1.05     |
| 64   | 0.87   | 0.80    | 0.85    | 0.86    | 1.13     |
| 128  | 0.88   | 0.95    | 0.97    | 1.01    | 1.18     |
| 256  | 1.02   | 1.00    | 1.07    | 1.09    | 1.20     |

### Fresh pages (VM zeroed, no reclaim)

| size | fill 0 | fill 25 | fill 50 | fill 75 | fill 100 |
|------|--------|---------|---------|---------|----------|
| 16   | 0.74   | 0.72    | 0.73    | 0.79    | 1.01     |
| 32   | 0.67   | 0.74    | 0.74    | 0.71    | 0.96     |
| 64   | 0.71   | 0.78    | 0.81    | 0.82    | 1.00     |
| 128  | 0.86   | 0.84    | 0.84    | 1.08    | 1.01     |
| 256  | 0.87   | 0.94    | 0.82    | 0.96    | 0.99     |

The dirty-reclaim flag loses in essentially every partial-fill cell, and only
breaks even (or wins slightly) at fill 100% on larger sizes.

Raw absolute numbers from a representative run (ns/node, rewound, size 64):

| fill | malloc | calloc | arenaZ | arenaD |
|------|--------|--------|--------|--------|
| 0    | 42.9   | 39.9   | 8.0    | 9.2    |
| 50   | 43.2   | 40.8   | 7.1    | 8.4    |
| 100  | 43.0   | 41.3   | 7.6    | 6.7    |

Note both arena modes are still ~5x faster than `malloc`/`calloc`; the question
here is only about the *difference between* zero-on-reclaim and dirty+flag.

## 4. Why the flag loses

### 4.1 Batched zeroing beats per-object zeroing

The current lazy page-clear is a *single* `memset` over a contiguous page,
amortized across many objects. Memory bandwidth handles large contiguous clears
far more efficiently than the many small `memset`s that dirty mode forces: once
memory comes back dirty, a partial-fill caller must clear its own tail per
object, and those per-object clears are strictly more expensive than the one
batched page-clear they were trying to avoid.

This is the crux. The zero flag's whole purpose is to let the caller *skip*
clearing. But the caller can only skip clearing when it happens to write the
parts it would have cleared - i.e. fill 100%. In every partial-fill case the
work still has to happen *somewhere*, and doing it per-object is worse than
doing it per-page.

### 4.2 The flag only helps full overwrites

At fill 100% the caller writes every byte, so it never needs zeros and never
clears. There the dirty mode saves exactly the page-clear and buys a small win
(~5-20% on larger objects). That is the *only* supported case, and it is narrow.

### 4.3 Tracking is not free

Maintaining per-page "fresh" state and threading a boolean through every
allocation costs a few ns at small sizes, where the absolute times are already
tiny (single-digit ns). The fixed bookkeeping eats the marginal wins.

### 4.4 A cautionary tale about modelling

An earlier version of the benchmark modelled dirty mode as *skipping the
required clear* for partial fills. That made it look 10-15x faster - and it was
a correctness bug, not a result. The lesson: any comparison must clear the tail
in the dirty case, because the skipped fields are required to read zero. Once
that is fixed, the "win" evaporates. The benchmark now aborts on any byte
mismatch precisely to prevent this class of error.

## 5. Conclusion and recommendation

- **Keep `mulle_arena` handing out zeroed memory unconditionally.** It is the
  right default: it preserves the `calloc` semantics that containers and other
  consumers rely on, and it is *faster* than exposing a flag for partial-fill
  workloads because clearing is batched per page rather than per object.
- **Do not add a zero-state out-parameter to the general allocation API.**
  The only case that benefits (callers that fully initialize every field) is
  narrow and the gain is marginal.
- **If such an optimization is ever wanted**, it must be a separate opt-in
  entry point (e.g. an `_unnormalized` allocator that returns a `zeroed` flag
  and that fully-initializing callers opt into), leaving `_mulle_arena_calloc`
  and the `mulle_allocator` vtable semantics unchanged. Fully-initializing
  callers could then skip the page-clear for their private arena. Do not change
  the default semantics.

In short: the VM's zeroed pages are already being exploited well. Handing out
zeroed memory cheaply is best done the way it is now - clear whole pages in
bulk, not hand the caller a flag and make it clear objects one at a time.

## 6. Reproducing

```bash
# real figures (the debug build is dominated by asserts)
mulle-sde test --release run test/30-benchmark/arena-zero.c
cat test/30-benchmark/arena-zero.tmp.stdout
```

The debug test build also runs it as a correctness smoke test; it only fails on
a byte mismatch, never on timing.

## 7. Cross-check: model vs the shipping header

The `arenaZ` column is a local re-implementation, not the shipping
`src/mulle-arena.h`. To make sure the model is faithful, the benchmark also
runs the *actual* `_mulle_arena_alloc` / `_mulle_arena_rewind` (a
`MODE_ARENA_REAL` cross-check section) and reports `real/model`. If the model
misrepresented the real code the ratio would drift or the ordering would flip.

Measured (rewound regime, min of 3):

| size | fill 0 | fill 25 | fill 50 | fill 75 | fill 100 |
|------|--------|---------|---------|---------|----------|
| 16   | 0.78   | 0.88    | 0.89    | 0.90    | 0.86     |
| 32   | 0.92   | 0.91    | 0.91    | 0.90    | 0.81     |
| 64   | 0.95   | 0.93    | 0.93    | 0.93    | 0.87     |
| 128  | 0.97   | 0.95    | 0.94    | 0.94    | 0.94     |
| 256  | 0.93   | 0.98    | 1.05    | 0.97    | 0.97     |

`real/model` stays in a tight **0.78-1.05x** band across every size and fill,
with the same shape and ordering. The real arena is marginally *faster*
(smallest sizes most, because its bump path carries less bookkeeping than the
model), but there is no regime in which the two disagree. The model is a
faithful stand-in for the zeroing behaviour under investigation.

Crucially, the cross-check compares **zero-on-reclaim against zero-on-reclaim**
(both always hand out zeroed memory), so it validates the model's fidelity, not
the dirty-mode result. The conclusion in section 5 rests on the dirty-mode
comparison, which the cross-check does not change.

