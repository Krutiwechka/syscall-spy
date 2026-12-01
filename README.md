# syscall_spy

**syscall_spy** is a lightweight `LD_PRELOAD` shared library written in Rust for intercepting and tracing file-related `libc` calls on Linux. It hooks standard I/O functions via `dlsym(RTLD_NEXT)` and logs detailed call arguments, resolved file paths, return values, and `errno` directly to `stderr`.

## Features

* **Syscall wrapper interception:** Hooks `open`, `openat`, `read`, `write`, and `close` calls at the `libc` level.
* **File descriptor resolution:** Automatically resolves numeric file descriptors to their actual paths via `/proc/self/fd/<fd>`.
* **Zero-allocation logging:** Formats log messages using fixed-size stack buffers and writes directly to `stderr` (`fd 2`) without triggering recursive hooks.
* **Transparent `errno` handling:** Preserves the original `errno` across internal logging and path resolution calls so target applications behave identically.
* **Fast symbol caching:** Caches resolved `RTLD_NEXT` function pointers using lock-free `AtomicPtr` lookups.

## Requirements

* **OS:** Linux (relies on `/proc/self/fd` and `RTLD_NEXT`).
* **Rust Toolchain:** Rust toolchain supporting Rust 2024 edition

## Building

Build the shared library in release mode:

```shell
cargo build --release
```

The compiled shared object will be located at `target/release/libsyscall_spy.so`.

## Usage

Inject the library into any dynamically linked Linux executable using the `LD_PRELOAD` environment variable:

```shell
LD_PRELOAD=./target/release/libsyscall_spy.so <command>
```

### Example Output

All intercepted calls are printed to `stderr` with the `[SPY]` prefix:

```text
[SPY] write(fd = 1(/dev/pts/0), buf = 0x7962c03b7000, count = 7617) = 7617
[SPY] read(fd = 3(/home/timojj/rust/syscall_spy/src/lib.rs), buf = 0x7962c03b7000, count = 262144) = 0
[SPY] close(fd = 3(/home/timojj/rust/syscall_spy/src/lib.rs)) = 0
```

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE).
