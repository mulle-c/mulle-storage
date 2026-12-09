# mulle-storage

#### 🛅 Memory management for tree nodes

Why not just use `malloc` ? **mulle-storage** can be useful as a storage for 
nodes of a tree. It's likely faster and it may produce less fragmentation and 
it may improve locality of reference. Freed nodes will be reused. All the tree
nodes can be "blown" away at once, without having to free each node
individually.

Why not use a `mulle_structarray` ?  A struct array can realloc and so pointers
inside the struct array are not stable.


## Components

| Component | Description |
|-----------|-------------|
| `mulle_storage` | Fixed-size node pool with pointer-based access. Freed nodes are recycled via an internal free-list. |
| `mulle_indexedstorage` | Fixed-size node pool with integer index-based access. |
| `mulle_arena` | Variable-size bump allocator. No individual free—everything is released at once on `done` or `reset`. Subclasses `mulle_allocator` so it can be passed to any code expecting one. |


## mulle_arena

`mulle_arena` is a bump/arena allocator for variable-sized allocations with
scoped lifetime. Use it when all allocations die at the same time (per-request,
per-frame, parser scratch, builder patterns).

It implements `MULLE_ALLOCATOR_BASE`, so you can use it as a drop-in
`mulle_allocator *`:

``` c
struct mulle_arena   arena;

_mulle_arena_init( &arena, 4096, NULL);

struct mulle_allocator  *allocator = _mulle_arena_get_allocator( &arena);
// use allocator with any mulle container...

_mulle_arena_done( &arena);  // frees everything at once
```

Allocator protocol semantics: `calloc` bumps + zeroes, `realloc` extends the
last allocation in place when possible (otherwise alloc + copy), `free` is a
no-op.


## Memory Model

Freed nodes are never returned to the system allocator. They are kept in an
internal free-list and reused on subsequent allocations. All memory is released
at once when `_mulle_storage_done` (or `_mulle_indexedstorage_done`) is called.
This means the high-water mark is permanent for the lifetime of the storage.

mulle-storage is **not thread-safe**. If you need to access a storage from
multiple threads, you must provide external synchronization.


## Benchmark

`test/30-benchmark/benchmark.c` (runs with `mulle-sde test`). Release build
(`-O2 -DNDEBUG`), 1M nodes of 32 bytes, capacity 64. Per-operation
nanoseconds; teardown is the cost of destroying the whole pool at once.

| allocator       | growth | lifo churn | random churn | teardown (1M) | system allocs |
|-----------------|--------|------------|--------------|---------------|---------------|
| `malloc`        | 24 ns  | 28 ns      | 13 ns        | 13.7 ms       | 1,000,000     |
| naive free-list | 27 ns  | 11 ns      | 11 ns        | 18.0 ms       | 1,000,000     |
| mulle-storage   | 14 ns  | 11 ns      | 12 ns        | 1.9 ms        | 15,626        |

mulle-storage vs `malloc`: ~1.8x faster growth, ~2.6x faster LIFO churn,
parity on random churn, ~7x faster bulk teardown, and **64x fewer system
allocations**.

The `capacity` argument of `_mulle_storage_init` is the bucket size: growing
to 1M nodes needs 250,000 / 15,626 / 978 system allocations for capacity
4 / 64 / 1024.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/mulle-c/mulle-storage.svg) ![standard: C11](pix/c11.svg) ![apis: ansi](pix/apis-ansi.svg) ![memory: allocator](pix/memory-allocator.svg) ![threads: singlethreaded](pix/thread-singlethreaded.svg) [![Build Status](https://github.com/mulle-c/mulle-storage/workflows/CI/badge.svg)](//github.com/mulle-c/mulle-storage/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for mulle-storage](https://deepwiki.com/mulle-c/mulle-storage)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)




### You are here

![Overview](overview.dot.svg)





## Add

### Add mulle-storage via mulle-core

mulle-storage is a component of the
[mulle-core](//github.com/mulle-core/mulle-core) library.
In your code include its umbrella header:

``` c
#include <mulle-core/mulle-core.h>
```

Add mulle-core to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

target_link_libraries( ${PROJECT_NAME} PUBLIC mulle-core)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add mulle-core/mulle-core
```




### Add mulle-storage as a cmake subproject

In your code include its header:

``` c
#include <mulle-storage/mulle-storage.h>
```

Add mulle-storage and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( MULLE__C11_TAG "master" CACHE STRING "branch or tag to fetch mulle-c11 from")

FetchContent_Declare( MULLE__C11
   GIT_REPOSITORY https://github.com/mulle-c/mulle-c11.git
   GIT_TAG        "${MULLE__C11_TAG}")
FetchContent_MakeAvailable( MULLE__C11)

set( MULLE__ALLOCATOR_TAG "master" CACHE STRING "branch or tag to fetch mulle-allocator from")

FetchContent_Declare( MULLE__ALLOCATOR
   GIT_REPOSITORY https://github.com/mulle-c/mulle-allocator.git
   GIT_TAG        "${MULLE__ALLOCATOR_TAG}")
FetchContent_MakeAvailable( MULLE__ALLOCATOR)

set( MULLE__DATA_TAG "master" CACHE STRING "branch or tag to fetch mulle-data from")

FetchContent_Declare( MULLE__DATA
   GIT_REPOSITORY https://github.com/mulle-c/mulle-data.git
   GIT_TAG        "${MULLE__DATA_TAG}")
FetchContent_MakeAvailable( MULLE__DATA)

set( MULLE__CONTAINER_TAG "master" CACHE STRING "branch or tag to fetch mulle-container from")

FetchContent_Declare( MULLE__CONTAINER
   GIT_REPOSITORY https://github.com/mulle-c/mulle-container.git
   GIT_TAG        "${MULLE__CONTAINER_TAG}")
FetchContent_MakeAvailable( MULLE__CONTAINER)

set( MULLE__STORAGE_TAG "master" CACHE STRING "branch or tag to fetch mulle-storage from")

FetchContent_Declare( MULLE__STORAGE
   GIT_REPOSITORY https://github.com/mulle-c/mulle-storage.git
   GIT_TAG        "${MULLE__STORAGE_TAG}")
FetchContent_MakeAvailable( MULLE__STORAGE)

target_link_libraries( ${PROJECT_NAME} PUBLIC mulle-storage)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:mulle-c/mulle-storage
```

## Individual Install

Install all the prerequisites.

``` bash
PREFIX=/tmp/usr/local
BUILD_DIR="mulle-storage/build"

cmake -S "mulle-storage" -B "${BUILD_DIR}"    \
  -DCMAKE_BUILD_TYPE="Release"                  \
  -DCMAKE_INSTALL_PREFIX="${PREFIX}"            \
  -DCMAKE_PREFIX_PATH="${PREFIX}"               \
  -DCMAKE_C_FLAGS="-I"${PREFIX}"/include"       \
&& cmake --build "${BUILD_DIR}"  --parallel     \
&& cmake --install "${BUILD_DIR}"
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



