+++
title = 'relibc for QNX 7.1 and 8.0'
date = '2026-09-11T19:57:00+02:00'
draft = false
slug = '003-relibc-qnx'
summary = 'My port of relibc, the C library written in Rust, to QNX 7.1 and 8.0 on AArch64: libc and start files built with rustup’s nightly and Arm GCC, with no QNX SDP.'
+++

The [sysroot without the SDP](/posts/002-rust-qnx/#without-the-sdp) from the previous post builds the startup objects from source, but QNX’s libraries are only stubs there: names and symbols without code. Programs link against the stubs and use QNX’s own libraries on the target.

A better solution is a real C library. I ported [relibc](https://gitlab.redox-os.org/redox-os/relibc), the C library written in Rust for Redox and Linux, to QNX Neutrino 7.1 and 8.0 on AArch64, and published it in my unofficial fork [relibc-qnx](https://github.com/NikeKhin/relibc-qnx), on its default branch `qnx/main`. relibc talks to the Neutrino kernel, the process manager and the resource managers directly, with the kernel calls and messages QNX’s own C library uses. So nothing from the SDP is needed to build, and programs don’t use QNX’s C library on the target. It’s MIT-licensed, like upstream relibc.

## What you need

- [rustup](https://rustup.rs/), with the nightly that the repository’s `rust-toolchain.toml` names and its `rust-src` component.
- [cbindgen](https://github.com/mozilla/cbindgen), which generates most of the C headers: `cargo install cbindgen`.
- Arm GNU Toolchain 15.2.Rel1 for `aarch64-none-elf`, as in the [first post](/posts/000-crosscompile/), with its `bin` directory on `PATH`.
- Python 3 and git.

## Build

```sh
git clone --recursive https://github.com/NikeKhin/relibc-qnx.git
cd relibc-qnx
# QNX 7.1
qnx/build-qnx.sh
# QNX 8.0
TARGET_SPEC=targets/aarch64-unknown-nto-qnx800.json qnx/build-qnx.sh
```

Each build leaves in `target/aarch64-unknown-nto-qnx710/release/` (`…qnx800…` for 8.0):

- `libc.a`, and `libc.so`, which is also relibc’s dynamic linker;
- start files for each link mode: `crt1.o`, `Scrt1.o`, `rcrt1.o`, `gcrt1.o`, `grcrt1.o`, `crti.o`, `crtn.o` and `crtbeginS.o`;
- `cxxabi.o`, which C++ needs besides GCC’s `libsupc++`;
- `sysroot/`, with the libraries in `aarch64le/lib` and the headers in `usr/include`.

## Build a C program

Compile against relibc’s headers and GCC’s own, not newlib’s, and link with the driver `qnx/qnx-gcc`:

```sh
SYSROOT=$PWD/target/aarch64-unknown-nto-qnx710/release/sysroot
CFLAGS="-D__QNXNTO__ -nostdinc -isystem $SYSROOT/usr/include \
  -isystem $(aarch64-none-elf-gcc -print-file-name=include) \
  -mno-outline-atomics"
qnx/qnx-gcc $CFLAGS -o hello hello.c
```

This makes a static executable that carries its own C library. For 8.0, take the `…qnx800…` sysroot and set `TARGET_SPEC` as for the build. `-pie` and `-shared` link against `libc.so` instead, and `qnx/qnx-g++` links C++. The [README](https://github.com/NikeKhin/relibc-qnx#readme) has the other link modes, the flags for C++, the specs file for using GCC directly, and the checks.

## What’s not there yet

- Rust’s `std`, whose QNX support is written for QNX’s own C library. Rust code can call relibc as `no_std` code through `extern "C"`. For `std`, keep the toolchain from the previous post.
- The C++ standard library. C++ gets `libsupc++`: `new` and `delete`, exceptions and RTTI, but no containers, strings or streams.
