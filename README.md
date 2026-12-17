# mini_lib_c

A minimal, freestanding C standard library for Linux x86-64: a small replacement for glibc in
which every function either does its work in plain C or calls the kernel directly through
system calls. Programs are linked against `libc.a` instead of the system libc.

> The system call layer (`syscall.c`), the program startup code (`crt/`), `read` / `write`, `exit`
> and the headers were provided as starter code; the functions listed below are my implementation.

## What I implemented

| Area | Functions | Notes |
|---|---|---|
| Strings | `strcpy`, `strncpy`, `strcat`, `strncat`, `strcmp`, `strncmp`, `strlen`, `strchr`, `strrchr`, `strstr`, `strrstr` | plain C, no system calls |
| Memory | `memcpy`, `memmove`, `memcmp`, `memset` | `memmove` handles overlapping buffers |
| Allocation | `malloc`, `calloc`, `realloc`, `reallocarray`, `free` | each allocation is its own anonymous `mmap` |
| Memory mapping | `mmap`, `mremap`, `munmap` | thin wrappers over the system calls |
| Files | `open`, `close`, `lseek`, `truncate`, `ftruncate` | |
| File status | `stat`, `fstat` | |
| Output | `puts` | built on `write` |
| Time | `nanosleep`, `sleep` | `sleep` is built on `nanosleep` |

Every wrapper follows the libc convention: when the kernel returns a negative error code, the
function sets `errno` and returns `-1` (or `MAP_FAILED` for `mmap`).

## Build

```bash
cd src
make
```

This produces `src/libc.a`, which a test program is linked against with `-nostdlib`.

## Possible improvements

- `malloc` maps a separate region for every allocation, which wastes memory on small requests;
  a free list over larger chunks would fix that.
- `fstatat` is not implemented (only `stat` and `fstat`).
