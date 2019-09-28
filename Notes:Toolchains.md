# Toolchain Integration in pkgsrc

* Genr'l Considerations - _Toolchain Kind_
    * LLVM
        * LLVM tools - clang, compiler-rt
        * LLVM linker - lld
        * Other LLVM tools (ranlib, ar, objcopy, objdump, ...)
        * LLVM libc++, libc++abi
        * LLVM libunwind
    * GCC
        * GCC (gcc, g++)
        * GNU binutils (GNU ld, ....)
        * GNU stdlib c++
        * libunwind (GPL)
    * Other
        * (??)
    * Common Considerations
        * Integration with host/sysroot runtime linker
            * Usage Case: LLVM lld and the host runtime linker under "Some" BSD
            * Usage Case: GNU ld and  host runtime linker under "Most" Linux
            * Usage Case: Other (...)
        * libtool usage, in various projects
            * GNU libtool
            * jlibtool (APR, subsq. FreeRADIUS)
            * [...]
    * Advanced Topics
        * Building with alternate libc (`wip/musl` or other)
        * Building for alternate sysroot
        * Alternate configurations when building LLVM components under pkgsrc
            * CMake in LLVM builds
            * LLVM component dependencies; pkg component dependencies
            * "Features" in Multi-Component LLVM Build Configuration: rtlib/compiler-rt, linker/lld, stdlib/libc++, ... libunwind (GPL or LLVM), ...
        * "Linkage Conflicts" 
            * Supplemental Topic: Host bytecode linker formats (ELF, COFF, ...)
            * "Linkage" in the host runtime linker environment
                * NB: SSL, zlib, ....
                * Context: host/sysroot
            * "Linkage" in the pkg compiler environment
                * LLVM libc++ and/or GNU stdlib c++
                * LLVM rtlib - general usage; Usage for analysis with clang and compiler-rt
                * GPL libunwind or LLVM libunwind
                * Context: pkg-build filesystem (typically, pursuant to installation for arbitrary bytecode, in the host/sysroot filesystem)
* Toolchain Configuration for Builds
    * Genr'l Considerations
        * Concept: Host Toolchain
        * Concept: pkgsrc Toolchain (i.e LLVM, GCC, or other toolchain built w/ pkgsrc)
    * compiler-mk in pkgsrc
    * ccache and the _build toolchain_
    * Note: Hard-coded values in `libtool` (??) (one libtool per toolchain?)
* Add'l Topics
    * Linkage Analysis for "Post-Build" - Reviewing `+BUILD_INFO` - pkg `REQUIRES` and pkg dependency specifications (See also, host bytecode formats; buildlink 3; `USE_NATIVE` and `USE_PKGSRC`)
    * Full-Lifecycle Analysis with LLVM Compiler Tools
    * Tentative Concept: "One Toolchain per pkg `LOCALBASE`" (??)
        * See also, "Linkage Conflicts"