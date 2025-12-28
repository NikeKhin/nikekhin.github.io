+++
title = 'Cross-compiling Nim 2 for QNX 7.1 and 8.0 on AArch64'
date = '2025-12-28T11:02:38+01:00'
draft = false
slug = '001-nim-qnx'
summary = 'Two switches in nim.cfg let me build QNX applications with the Arm GCC setup from previous post.'
+++

I reused [Arm GCC and `nto.specs` from previous post](/posts/000-crosscompile/) with Nim 2.2.6. After adding two SDPs to `nim.cfg`, I can switch between QNX 7.1 and 8.0 by changing one digit.

```sh
nim c -d:qnx7 hello.nim
nim c -d:qnx8 hello.nim
```

The binaries land in `build/qnx7/hello` and `build/qnx8/hello`. 

## My Nim configuration

I put this in `~/.config/nim/nim.cfg` on my PC. For a single project, put it beside the main module in `nim.cfg` instead. Adjust the paths to match your Arm GCC and QNX installations.

```text
@if qnx7 or qnx8:
  os:qnx
  cpu:arm64
  cc:gcc
  threads:on
  arm64.qnx.gcc.exe = "aarch64-none-elf-gcc"
  arm64.qnx.gcc.linkerexe = "aarch64-none-elf-gcc"
  qnx.gccroot %= ".../gcc152"
  arm64.qnx.gcc.path %= "${qnx.gccroot}/bin"

  @if qnx7:
    nimcache = "/$nimcache/qnx7"
    outdir = "$projectpath/build/qnx7"
    qnx.root %= ".../qnx710/target/qnx7"
    qnx.crt %= "${qnx.root}/../../host/darwin/x86_64/usr/lib/gcc/aarch64-unknown-nto-qnx7.1.0/8.3.0"
    passC = "-D__QNX__"
  @else:
    nimcache = "/$nimcache/qnx8"
    outdir = "$projectpath/build/qnx8"
    qnx.root %= ".../qnx800/target/qnx"
    qnx.crt %= "${qnx.root}/../../host/win64/x86_64/usr/lib/gcc/aarch64-unknown-nto-qnx8.0.0/12.2.0"
    passC = "-D__QNX__=800"
  @end

  passC = "-specs=nto.specs"
  passC %= "--sysroot=\"${qnx.root}\" -nostdinc -mno-outline-atomics"
  passC %= "-isystem \"${qnx.root}/usr/include\""
  passC %= "-isystem \"${qnx.gccroot}/lib/gcc/aarch64-none-elf/15.2.1/include\""
  arm64.qnx.gcc.options.linker %= "--sysroot=\"${qnx.root}\" -specs=nto.specs -L\"${qnx.crt}\""
@end
```

Add `--listCmd` to see the GCC commands. 