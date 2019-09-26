# Topic: Pathname Parameterization in **pkgsrc**

## Genr'l Outline

* Pathname Parameterization in the Build Environment
    * `DISTDIR` and `DISTFILES`
    * `WRKDIR`, `WRKSRC`
        * **Topic:** Parameterizing `WRKDIR` for _target system_ name
            * Usage case: Multi-System builds from a single pkgsrc source tree on the same build host; Optional sharing for the pkgsrc filesystem, on the build host, via nfs (note also: locking, in pkgsrc)
            * Topic: Defining a `PKG_HOSTNAME`
                * Reusing the original `OBJHOSTNAME` pattern: **`PKG_HOSTNAME != ${UNAME} -n`**
            * Topic: Using `OBJHOSTNAME`
                * Deriving `OBJHOSTNAME` from `PKG_HOSTNAME`, when not previously defined: **`OBJHOSTNAME ?= ${PKG_HOSTNAME}`**
            * Example `mk.conf` specification: **`WRKDIR_BASENAME=work.${PKG_HOSTNAME}.${OBJHOSTNAME}`**
    * Topic: Using pkgsrc **buildlik3** - Note, Pathname Parameterization with buildlink3
        * [Introduction, pkgsrc buildlink 3]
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

