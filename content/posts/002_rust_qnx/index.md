+++
title = 'Building Rust toolchain for QNX 7.1 and 8.0'
date = '2025-12-29T19:19:00+01:00'
draft = false
slug = '002-rust-qnx'
summary = 'A Rust toolchain for QNX 7.1 and 8.0 on Apple Silicon: the stock nightly compiler, two target files that link with Arm GCC and nto.specs, and the standard library built once per target.'
+++

Rust knows QNX Neutrino as `nto`, with [targets for QNX 7.1 and 8.0](https://github.com/rust-lang/rust/blob/main/src/doc/rustc/src/platform-support/nto-qnx.md). It’s Tier 3, so rustup has no standard library, and links with `qcc`. To support more host platforms like ARM MacOs and be opensource I made use of crosscompiling setup for C/C++ and Nim using stock Arm GCC with custom nto.specs to finetune linker output fro QNX platforms. 

So I built own toolchain: the stock nightly compiler, two target files that link with [Arm GCC and nto.specs from previous post](/posts/000-crosscompile/#specs-file-for-qnx), and the standard library built once per target. One command now builds a program for both QNX versions.

```sh
cargo +qnx build --release --target qnx710 --target qnx800
```

## What you need

- [rustup](https://rustup.rs/) and a host C toolchain.
- Arm GNU Toolchain 15.2.Rel1 for `aarch64-none-elf`, with [nto.specs from the previous post](/posts/000-crosscompile/#specs-file-for-qnx) saved in its `aarch64-none-elf/lib/` directory.
- The QNX 7.1 and 8.0 SDPs, or the [sysroot without the SDP](#without-the-sdp).

In each new terminal, put rustup’s launchers and Arm GCC first.

```sh
export PATH="$HOME/.cargo/bin:.../gcc152/bin:$PATH"
```

## The target files

`qnx710.json` and `qnx800.json` are Rust’s built-in `aarch64-unknown-nto-qnx710` and `aarch64-unknown-nto-qnx800` targets, changed to link with Arm GCC and nto.specs. Here’s `qnx800.json`.

```json
{
  "arch": "aarch64",
  "crt-objects-fallback": "false",
  "crt-static-respected": true,
  "data-layout": "e-m:e-p270:32:32-p271:32:32-p272:64:64-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128-Fn32",
  "default-uwtable": true,
  "dynamic-linking": true,
  "env": "nto80",
  "features": "+v8a",
  "has-rpath": true,
  "linker": "aarch64-none-elf-gcc",
  "linker-flavor": "gnu-cc",
  "llvm-target": "aarch64-unknown-unknown",
  "max-atomic-width": 128,
  "os": "nto",
  "position-independent-executables": true,
  "pre-link-args": {
    "gnu-cc": [
      "--sysroot=.../qnx800/target/qnx",
      "-specs=nto.specs",
      "-L.../qnx800/host/.../usr/lib/gcc/aarch64-unknown-nto-qnx8.0.0/12.2.0"
    ]
  },
  "relro-level": "full",
  "static-position-independent-executables": true,
  "target-family": [
    "unix"
  ],
  "target-pointer-width": 64,
  "no-default-libraries": false
}
```

Only `pre-link-args` depends on the machine. `--sysroot` is the SDP’s target directory with the QNX libraries and startup objects. `-L` is the SDP’s GCC runtime directory with `crtbegin.o`, `crtend.o` and `libgcc_eh.a`, which my 8.0 SDP has only under one of its `host/...` folders. Adjust both paths for your SDP. For the [sysroot without the SDP](#without-the-sdp), `--sysroot` is `.../rust-qnx/sysroot/qnx800` and there’s no `-L` line. `qnx710.json` differs only in `"env": "nto71"` and its paths.

## Build the toolchain

Save the two target files in `.../rust-qnx`. Then copy a pinned nightly next to them, add the targets and register the copy with rustup as `qnx`.

```sh
rustup toolchain install nightly-2025-12-25 --profile minimal --component rust-src
cd .../rust-qnx
cp -R "$(rustc +nightly-2025-12-25 --print sysroot)" toolchain
mkdir -p toolchain/lib/rustlib/qnx710/lib toolchain/lib/rustlib/qnx800/lib
cp qnx710.json toolchain/lib/rustlib/qnx710/target.json
cp qnx800.json toolchain/lib/rustlib/qnx800/target.json
rustup toolchain link qnx "$PWD/toolchain"
```

Build the standard library once for both targets and install it in the toolchain.

```sh
cargo +qnx new --bin --vcs none std-build
cd std-build
cargo +qnx test --release --no-run -Zbuild-std --target qnx710 --target qnx800
cd ..
cp std-build/target/qnx710/release/deps/*.rlib toolchain/lib/rustlib/qnx710/lib/
cp std-build/target/qnx800/release/deps/*.rlib toolchain/lib/rustlib/qnx800/lib/
```

I got 25 libraries per target. Projects built with `+qnx` now will find them without `-Zbuild-std`.

## Build a program

```sh
cargo +qnx new --bin hello-qnx
cd hello-qnx
cargo +qnx build --release --target qnx710 --target qnx800
```

This writes `target/qnx710/release/hello-qnx` and `target/qnx800/release/hello-qnx`. 

## Without the SDP

`--sysroot` doesn’t have to be the SDP. [rust-qnx-sysroot.tar.gz](rust-qnx-sysroot.tar.gz) makes one from public sources: the startup objects built from source, and stubs of the QNX libraries, which have their names and symbols but no code. `ld` needs nothing more from a library, and on the target QNX’s own libraries load. Its `README.md` says where each part comes from, under which licence, and how to build everything without an SDP.

With the toolchain above, unpack it in the folder that holds `rust-qnx`, make the sysroot and point both targets at it.

```sh
cd ...
tar -xzf .../rust-qnx-sysroot.tar.gz
cd rust-qnx
sh mksysroot.sh qnx710 qnx800
sh sysroot/crt/build.sh
```

