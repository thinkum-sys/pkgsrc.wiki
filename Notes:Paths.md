# Topic: Pathname Parameterization in **pkgsrc**

## Genr'l Outline

* Pathname Parameterization in the Build Environment
    * `DISTDIR` and `DISTFILES`
    * `WRKDIR`, `WRKSRC`
        * **Topic:** Parameterizing `WRKDIR` for _target system_ name
            * Usage case: Multi-System builds from a single pkgsrc source tree on the same build host; Optional sharing for the pkgsrc filesystem, on the build host, via nfs (note also: locking, in pkgsrc)
            * Topic: Defining a `PKG_HOSTNAME`
                * Genr'l Usage: Differentiating pathnames used (R/W) by the _package build host_, on shared filesystems
                * **`PKG_HOSTNAME != ${UNAME} -n`**
                * Reusing the original `OBJHOSTNAME` specification
            * Supplemental Topic: Using `OBJHOSTNAME` in pathnames for multi-localbase builds on the same host
                * In order to differentiate between individual _build trees_ and corresponding _localbase filesystems_ on the same host, the parameters `WRKDIR_BASENAME` and `PACKAGES` may be set as to include the value of `OBJHOSTNAME` -- assuming, a unique `OBJHOSTNAME` for each set of _build tree_ and _localbase filesystem_, on each _build host_
                * Deriving a default `OBJHOSTNAME` from `PKG_HOSTNAME`, in site main `mk.conf`, when not previously defined:
                    * **`OBJHOSTNAME ?= ${PKG_HOSTNAME}`**
                * Each _localbase filesystem_ may be installed with a unique `mk.conf` such that may set any parameters specific to the _localbase filesystem_ -- including `OBJHOSTNAME` -- then _source_, via `.include`, the site main `mk.conf`
                    * This may not, in itself, resolve some concerns contingent of _change management_ for site mk-files
                * The pkgsrc mk-files may be patched as to allow for conditionally including a file `site.pkg.mk` when the file can be found in bmake(1) `.PATH`. Such a file may be used to override any values that may not be set effectively in the `mk.conf` system
                * Usage Case: Systems Testing for Alternate Build Configurations
            * Example `mk.conf` specification, affecting `WRKDIR` via assignment to `WRKDIR_BASENAME`
                * **`WRKDIR_BASENAME=work.${PKG_HOSTNAME}.${OBJHOSTNAME}`**
            * Example `mk.conf` specification for  `PACKAGES`, in a conditional/direct assignment to the variable:
                * **`PACKAGES?= ${PKGSRCDIR}/packages.${OBJHOSTNAME}`**
                * Assumption: The `PACKAGES` filesystem will not be shared over NFS. Otherwise, the pathname could be set to include the value of `PKG_HOSTNAME` similarly.
    * Topic: Using pkgsrc **buildlink3** - Note, Pathname Parameterization in the _Build Filesystem_, with buildlink3
        * [Introduction, using buildlink 3 when defining new pkgsrc ports]
        * `BUILDLINK_PREFIX.<name>`
        * [... usage, examples ...]
    * Topic: Building with CMake - Note, CMake _build path_
    * [...]

* Pathname Parameterization in the Userspace Environment
    * Reference: pkgsrc mk-files
        * `pkgsrc:mk/pkgtasks/directories.mk`
        * [...]
    * Topic: _Trust_ and System Verification - Concerns (and system pathnames)
        * Topic: OpenSSL
        * Topic: GPG
        * Topic: PKCS...
        * Topic: Updates to export policy about cryptographic software, circa (POTUS44)
        * Topic: Using System Verification
            * [...] [Indemnification Clause Here] [...]
            * `pam` (Admin)
            * `su` and `sudo` (Admin)
            * Certificates in OpenSSL (Admin; Userspace)
            * Signatures in OpenPGP, GPG (Admin; Userspace)
            * Kerberos, GSS API, and SASL (Admin; Userspace)
            * [...]
    * Topic: XDG common pathnames
        * **Supplemental Topic: X11 in pkgsrc**
            * Topic: The Modular X Window System in pkgsrc 
                * Ed. NB, X11 development in OpenBSD
            * Supplemental Topic: `X11_TYPE` in pkgsrc
                * Supplemental Topic: `X11_TYPE == "native"`
                    * cf. `pkgsrc:mk/defaults/mk.conf`
                    * cf. `pkgsrc:mk/buildlink3/bsd.builtin.mk`
                        * main description available here, for `PREFER_PKGSRC` or `PREFER_NATIVE` and correlated pksrc build parameters
                    * Note also, pkgsrc/native dependencies supplemental to local `WITH_SYSROOT`
                        * `pkgsrc:mk/pthread.builtin.mk`
                        * `pkgsrc:mk/dlopen.builtin.mk`
    * Topic: DBus
    * Topic: Desktop Environments
        * Topic: Icon Files for Desktop Environments (NB: Glade)
        * Topic: Theme Files for Desktop Environments (NB: GTK+3, GTK+2, Qt 5, ...)
    * Pathname Parameterization in Individual Packages
        * For `PKGPATH` any of `lang/sbcl`, `wip/sbcl-git`
           * `SYS` logical pathname translations and the `WRKSRC`
               * Usage case: Interactive source review under SLIME, Emacs

