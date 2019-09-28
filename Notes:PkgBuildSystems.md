# Software Build Systems in pkgsrc

* Genr'l Considerations
    * [TBD]

* Specific Build Systems
    * GNU autotools, GNU make
    * CMake
    * Meson
        * Test: `target(meson-build)`
        * Common mk-files: `pkgsrc:devel/py-meson/build.mk` [...]
        * Using Meson on FreeBSD
            * Meson source code - `FIXME: Perhaps we should detect the linker in the environment?` in `get_compiler_uses_gnuld` in `mesonbuild/compilers/compilers.py` (meson-0.51.1)
            * Workaround: Use symbolic links in `PATH` (ld is lld)
            * Code snippet (ad hoc prototypical form) for using LLVM 8 from FreeBSD ports, under a pkgsrc prefix `/usr/pkg`, building a package under a `PORTDIR` defined in the environment:  `DEST=/usr/pkg/libexec/llvm8-host; mkdir -p $DEST; cd $DEST;  for F in ar nm ranlib objcopy objdump; do ln -sf ../../../local/bin/llvm-${F}80 $F; ln -sf ../../../local/bin/llvm-${F}80 llvm-${F}; ln -sf ../../../local/bin/llvm-${F}80 llvm-${F}80; done; ln -sf ../../../local/bin/ld.lld80 ld; ln -sf ../../../local/bin/ld.lld80 ld.lld; ln -sf ../../../local/bin/ld.lld80 ld.lld80; env PATH=${DEST}:${PATH} bmake -C ${PORTDIR} clean build package install`
    * Ninja
        * Used in Meson
    * Boost Jam (bjam)
    * [...]