Notes - Documentation in pkgsrc Source Components
=================================================

## Introduction - Remarks

* General Overview
    * The pkgsrc ports system - Introduction
        * pkgsrc in NetBSD
        * pkgsrc in Other Operating Systems
        * pkgsrc, bmake(1),and the build system mk-files
            * A general introduction to build system specification with bmake(1) in pkgsrc
                * General Makefile Syntax/Semantics -Variables and "Build Targets"; Operations on Variables and "Build Targets"
                * bmake(1) is not gmake(1) - differences in syntax, shell call patterns, mk-file debug output
                * Special features of bmake(1) - `MAKESYSPATH`; object bytecode paths; dirdeps, meta mode
            * The pkgsrc mk-file System (Unabridged)
                * Host mk-files - availability via pkgsrc `pkgtools/bootstrap-mk-files` and installation during pkgsrc bootstrap
                * The bmake(1) `MAKESYSPATH`; mk-file search paths; special variable/special makefile target `.PATH`
                * The mk-file System in the Host Environment - host `sys.mk` and `bsd.own.mk`; Common reuse as a well-known build specification system, for kernel builds in BSD operating systems
                * The mk-file System in the pkgsrc Environment - `bsd.pkg.mk`; pkg tools; [...]
    * Building with pkgsrc on heterogeneous systems - Remarks
        * pkgsrc `OPSYS`, `MACHNE_ARCH`
        * Building for cross-build with differing `MACHINE_ARCH` on "Build Host" and "Installation Host"
        * TBD: Building for cross-build with differing `OPSYS` and/or differing `MACHINE_ARCH` on Build/Installation Hosts
            * Note exiting work for cross-opsys building in AOSP [[developer.android.com][aosp-www]]
                * Android as a specific subset of Linux platforms
                    * Linux Kernel
                    * Software distribution (Android Platform) managed principally via OEM Builds of the Android source code, _plus arbitrary vendor-specific libraries_
                        * NB: UI Features and Gen'l Systemization in Vendor/Other Android (Android Platform) Builds (Samsung/Other)
                        * TBD: OEM support (Samsung) for the Samsung Knox environment. Note also, Samsung's internal ODIN system for Android device imaging
                        * Vendor GPU support, Vendor peripheral support - assuming any Vendor Patches on the Linux kernel and/or Android _base system_ libraries
                        * Note specialized toolchain support for some vendor hardware platforms - Snapdragon, Exynos, etc.
                        * Note non-OEM builds i.e "Mods" - Cyanogen Mod; LineageOS; Other [Indemnification Clause Here]
                    * Platform Concerns - Apps on Android - Privilege Limitation with SE Linux for Android Packages
                        * Standardization - POSIX 1003.1e, the Standard that Wasn't
                        * Privilege Limitation in BSD operating systems
                        * Solaris Zones (??)
                        * Userspace Privilege Limitation with Capsicum
                        * Back to Android - the APK process environment - filesystems, permissions, and the Android VM (Dalvik and ART)
                    *  Back to the Android Cross-Build - Android SDK and SDK tools; Toolchains distributed in the Android NDK
                        * Android SDK - Tools and support; IDE integration TBD; Distributions of Gradle and Maven plugins available separately
                        * Android NDK - Android "Native" Application Support; Supported "Build" platforms include: Linux PC desktop environments; OS X; Microsoft Windows
                        * Additional platform support available via operating systems' kernel/userspace emulation support
                            * LibC and Linux ELF support on non-Linux operating systems
                            * Host-Zone Hypervirtualization - BHyve and Xen; QEMU sys
                            * User-Zone Hypervirtualization - VirtualBox; QEMU user drivers
                            * Multi-System Support with libvirt - API; Configuration Syntax; Systems Management Tooling TBD
                        * Concept: Building for a Linux Android/ARM environment within a Linux PC/amd64 environment
                            * LLVM paths in NDK
                            * Android _base system_ headers and bytecode libraries in NDK
                            * Configuration for Cross-Builds using Android NDK
                                * Note special considerations _vis a vis_ pkgsrc - including _Target Bytecode Isolation_ within the effective _sysroot_ of the APK build
                            * Runtime Testing - Android in emulator environments
                            * Runtime Testing - Android in OEM environments
                            * Runtime Testing++ - Android in Non-OEM/Mod'ed Android environments (Cyanogen/LineageOS/Other)
    * System/Technical Documentation as an Intrinsic Feature of Quality Assurance (Q/A) and User Support
        * UNIX Manual Pages - and the Evolution of ROFF (markup/formatting)
        * Texinfo - is not Scribe (TeX in typesetting; Texinfo in hyperlinked/interactive technical documentation systems)
        * Media and the Documentation System - Continuous Media (HTML); Paged Media (PostScript, PDF); Console Media (Manual pages, texinfo, plain text)
        * Platform Help
            * GNOME Devhelp - Reference Documentation, typically _Introductions_ and _API documentation_; Typical gtk-doc distribution in an HTML format (PC desktop environments) under any one "Well Known" pathname; GNOME Devhelp as a technical documentation browser; Other media formats supported (e.g PDF for desktop or print environments)
            * Eclipse Help - Similar concerns; Typical presentation within the Eclipse IDE
            * Documentation in KDE/Qt - See previous
            * Texinfo as "The Original" in Platform-Oriented Technical Documentation Systems
                * In-Document Hyperlinking in Texinfo
                * The Texinfo 'dir' as an index of available system reference manuals, in Texinfo format
            * UNIX Manual Pages as a More Long-Evolved Technical Documentation System
                * Manual Page "See also" sections; Common syntax for manual page cross-references
                * "Well Known" UNIX manual page sections (1..8)
                * Additional UNIX manual page sections (tcl; PERL; ...)
    * Putting it Together for the Installation Host - documentation with pkgsrc in the host environment
        * pkgsrc mk-files - `mk/tools/texinfo.mk`
            * `USE_TOOLS+=makeinfo`
        * [...]
            * Texinfo
                * `INFO_FILES` - Boolean yes/no build flag
                * PKGPATH `devel/gtexinfo`
        * Of some additional reference
            * pkgsrc _system mk-files_ - `bsd.info.mk`
            * pkgsrc _system mk-files_ - `bsd.man.mk`


----

## Changesets/Patches - Overview

* `239fb91` [bsd.pkg.mk: Add optional include for site.pkg.mk](https://github.com/thinkum-sys/pkgsrc/commit/239fb919f5d87e5bd945d7acbda0f81df671ae99) as amended with [`5f4adec`](https://github.com/thinkum-sys/pkgsrc/commit/5f4adecd49296d21bd7613be0645abc4a45323e0)
    * The initial changeset's commit log describes how this patch may be integrated for establishing an automatic tool dependency onto `devel/gtexinfo` for ports that specify `USE_TOOLS += makeinfo`
    * The subsequent changeset comprises a cleanup on the former (NB: Delayed within the IDE git-stage integration)
    * Tested with build of local pkgsrc-wip, [changeset `1183dcf`: sbcl-git: Add build options; Update Makefile and PLIST for latest src](https://github.com/thinkum-sys/pkgsrc-wip/commit/1183dcf4839a87f81e07717b29be125de5b63fb2) [[amended - trim whitespace](https://github.com/thinkum-sys/pkgsrc-wip/commit/de572e1e659a85032bdef07d70b1b2fc8716352e)][[amended - versioning](https://github.com/thinkum-sys/pkgsrc-wip/commit/88e41c70e0ef7f5419df2b3a3c4ddc90b82ffc2a)]

----

## Additional Considerations

* Adding the `doc` option to ports that may provide gtk-doc in the pkg build
* Adding the `doc` option to other ports
* Doxygen; PDF
* Portable PDF annotations; Foxit PDF Reader for Linux
* Documentation for Q/A and Support - Source Review; Development Sprints, _vis a vis_ Scrum Concepts; The Whiteboard; Change Management Systems and the Web
* Concerning `compiler_commands.json` - Build EAR (BEAR), Ninja support, Meson (via Ninja); rtags; Code Coverage Analysis, API Review, and Source Review (Usage Cases)




[aosp-www]: https://developer.android.com/
