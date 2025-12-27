+++
title = 'Cross-compiling for QNX on AArch64 with Arm GCC'
date = '2025-12-27T19:10:31+01:00'
draft = false
slug = '000-crosscompile'
summary = 'How I got Arm’s bare-metal GCC to build AArch64 executables and libraries for QNX 7.1 and 8.0 with one specs file.'
+++

My first working setup for QNX 7.1 was a copy of Arm GNU 10.3-2021.07 with the QNX headers and libraries dropped in. Why that particular release? Its directory layout was a close match for GCC 8.3 in the QNX SDP.

These days the QNX files stay put. I got Arm GCC 15.2.1 building for both 7.1 and 8.0 and folded the two linker setups into a single `nto.specs` file.

## Where the files live

The last place I expected to find AArch64 objects was under `host/`. Both SDPs put `crtbegin.o` and `crtend.o` there, alongside the GCC runtime archives.

Here’s my setup, keep the trailing slashes on the first three paths.

```make
# QNX 7.1 and 8.0 target directories
QNX7=.../qnx710/target/qnx7/
QNX8=.../qnx800/target/qnx/

# Arm GCC installation root
GCC=.../gcc152/

# QNX builds of crtbegin.o, crtend.o and the GCC runtime libraries
GCC7_CRTLIB=$(QNX7)../../host/darwin/x86_64/usr/lib/gcc/aarch64-unknown-nto-qnx7.1.0/8.3.0
GCC8_CRTLIB=$(QNX8)../../host/win64/x86_64/usr/lib/gcc/aarch64-unknown-nto-qnx8.0.0/12.2.0
```

The `darwin` and `win64` names come from the SDP packages I had handy. Adjust the paths for yours. Adding `-Wl,-t` to the link command showed where the files came from on both SDKs.

The flags below are for QNX 8.0. For 7.1, use `$(QNX7)` and `$(GCC7_CRTLIB)` together.

## Compiling

Use `aarch64-none-elf-gcc` for C and `aarch64-none-elf-g++` for C++. Both are in `$(GCC)bin/`. Save the specs file below as `$(GCC)aarch64-none-elf/lib/nto.specs` so either driver can find it by name.

```text
--sysroot="$(QNX8)" -specs=nto.specs -nostdinc -mno-outline-atomics -D__QNX__=800
```

`-mno-outline-atomics` keeps AArch64 atomic operations inline. Otherwise GCC can emit calls to `__aarch64_*` helpers missing from my SDKs.

One surprise was that `--sysroot` alone still left the bare-metal headers on the search path. `-nostdinc` clears the lot, including GCC’s own headers. Add these directories back in order. Using `-isystem` suppresses most warnings from SDK headers and gives project headers on `-I` priority.

```text
-isystem "$(QNX8)usr/include/c++/v1/"                         # LLVM libc++ (C++ only)
-isystem "$(QNX8)usr/include/"                                # QNX C library and OS APIs
-isystem "$(GCC)lib/gcc/aarch64-none-elf/15.2.1/include/"     # GCC intrinsics
```

## Linking

For the final link, switch back to `aarch64-none-elf-gcc`, even for C++. Using `g++` here would pull in GNU libstdc++ alongside QNX’s LLVM libc++.

```text
--sysroot="$(QNX8)" -specs=nto.specs -L"$(GCC8_CRTLIB)"
```

If your IDE adds `-L` for you, put just `$(GCC8_CRTLIB)` in its library search path. The specs already add `aarch64le/lib` and `aarch64le/usr/lib` under the sysroot.

| Building | What changes |
| --- | --- |
| Dynamic executable | The flags above are enough. |
| Static executable | Add `-static`. Each dependency needs a static archive. |
| Shared library | Compile with `-fPIC` and link with `-shared`. |
| Static library | Use `$(GCC)bin/aarch64-none-elf-ar rcs` on the object files. No link step. |

## specs file for QNX

One difference between the two SDPs is `std::filesystem`. QNX 7.1 needs `libc++fs.a` for it. QNX 8.0 already has it in `libc++`. With `%:if-exists`, GCC adds the archive only when it’s there.[^specs]

```text
# AArch64 little-endian, QNX 7.1 and 8.0, Arm GNU Toolchain 15.2.1.
# Link with aarch64-none-elf-gcc --sysroot=<target> -L<SDK GCC runtime directory>.
# The -L directory must contain the QNX crtbegin.o, crtend.o and libgcc archives.
%rename link arm_link

# QNX libc supplies the stack protector symbols. Skip Arm's extra -lssp libraries.
%rename link_ssp arm_link_ssp

*qnx_defs:
-D__QNXNTO__ -D__LITTLEENDIAN__ -D_QNX_SOURCE

*cpp:
+ %(qnx_defs)

*startfile:
%{!shared:%R/aarch64le/lib/crt1.o} %R/aarch64le/lib/crti.o -l:crtbegin.o

*endfile:
-l:crtend.o %R/aarch64le/lib/crtn.o

*link:
%(arm_link) -L%R/aarch64le/lib -L%R/aarch64le/usr/lib \
%{!r:--eh-frame-hdr %{!static:-rpath-link %R/aarch64le/lib \
-rpath-link %R/aarch64le/usr/lib \
%{!shared:--dynamic-linker /usr/lib/ldqnx-64.so.2}}}

*libgcc:
%{static|static-libgcc:-lgcc;:-lgcc_s} -lgcc_eh

*lib:
--push-state --as-needed %:if-exists(%R/aarch64le/usr/lib/libc++fs.a) \
-lc++ -lm --pop-state -lc %{shared|pie:-lcS}

*link_gcc_c_sequence:
--start-group %{!nolibc:%L} %G --end-group

*self_spec:
+ %{pthread|pthreads:-D_REENTRANT %<pthread %<pthreads}

```

[^specs]: **Where do the rules run?**

    **Driver.** GCC looks up `self_spec` by name after loading the specs files. That’s why you won’t find `%(self_spec)` above. The rule adds `-D_REENTRANT` for either thread switch and uses `%<` to remove the switches before GCC can reject them.

    **Compilation.** `*qnx_defs:` gives the three defines a name. The `+` appends `%(qnx_defs)` to `*cpp:`. When GCC expands `%C` for a C or C++ compilation, that reference inserts the defines into the preprocessor options.

    **Linking.** GCC’s built-in `*link_command:` calls `%(link_gcc_c_sequence)`. Grouping `%L` and `%G` lets the linker rescan the archives for unresolved symbols.

    Run `aarch64-none-elf-gcc -dumpspecs` to see the built-in rules. A blank line ends each fragment.

    `%rename link arm_link` saves GCC’s original link rule. The new `*link:` calls it with `%(arm_link)` and adds QNX paths. `%R` expands to the selected sysroot plus any target suffix. Make expands `$(QNX8)` before GCC starts.

    **Shortcuts for built-in specs**

    | Syntax | Named spec | Purpose |
    | --- | --- | --- |
    | `%C` | `%(cpp)` | Preprocessor options |
    | `%1` | `%(cc1)` | C compiler options, also used by C++ here |
    | `%2` | `%(cc1plus)` | C++-specific options |
    | `%a` | `%(asm)` | Assembler options |
    | `%l` | `%(link)` | Linker options |
    | `%L` | `%(lib)` | Standard libraries |
    | `%G` | `%(libgcc)` | GCC runtime libraries |
    | `%S` | `%(startfile)` | Startup objects |
    | `%E` | `%(endfile)` | Termination objects |

    **Testing command-line options**

    | Expression | What GCC does |
    | --- | --- |
    | `%{static}` | Forward `-static` if present. |
    | `%{static:ABC}` | Emit `ABC` if `-static` is present. |
    | `%{!static:ABC}` | Emit `ABC` if `-static` is absent. |
    | `%{static:ABC;:XYZ}` | Emit `ABC` for `-static`, otherwise `XYZ`. |
    | `%{shared\|pie:ABC}` | Emit `ABC` if either `-shared` or `-pie` is present. |
    | `%{O*}` | Forward all matching `-O` options, such as `-O2` and `-Os`. |
    | `%{I*:%*}` | Emit each include directory without its `-I` prefix. `%*` supplies the matched argument. |
    | `%<static` | Remove `-static` from this point on. Earlier tests still see it. |

    In `*libgcc:`, either `-static` or `-static-libgcc` selects `-lgcc`. The fallback after `;:` is `-lgcc_s`. Tests can also nest. In `*link:`, all three checks (`!r`, `!static`, `!shared`) must pass before GCC adds the QNX loader path.

    **Spec functions**

    The three `if-exists` functions expect an absolute path.

    | Function | What GCC does |
    | --- | --- |
    | `%:getenv(VAR suffix)` | Read the exported `VAR` and append `suffix`. For `VAR=/sdk`, `%:getenv(VAR /lib)` gives `/sdk/lib`. An unset variable stops the build. |
    | `%:if-exists(path)` | Emit the absolute path if the file exists, otherwise nothing. This is the `libc++fs.a` check. |
    | `%:if-exists-else(path fallback)` | Emit the path if the file exists, otherwise `fallback`. |
    | `%:if-exists-then-else(path A B)` | Emit `A` if the file exists, otherwise `B`. Omit `B` for an empty fallback. |
    | `%:version-compare(...)` | Compare a switch’s version value with a version or range. Emit the supplied text on a match. |
    | `%:include(file)` | Load another specs file. This can go inside a condition. |
    | `%:replace-outfile(A B)` | Replace `A` with `B` in GCC’s list of linker inputs, including libraries. |
    | `%:remove-outfile(A)` | Drop `A` from that list. The file stays on disk. |

    Add `-###` to a GCC command to see the expanded arguments without running it. [GCC specs reference](https://gcc.gnu.org/onlinedocs/gcc/Spec-Files.html)
