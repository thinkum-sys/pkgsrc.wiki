# Development and Debugging with pkgsrc

**[Indemnification Clause Here]**

Genr'l Considerations
* Logging for Builds - FreeBSD `script` and `nb-script`
    * Differing cmdline syntax
    * Differing behaviors with regards to `${SHELL} -c`
    * Differing log output (header, footer lines)
    * `nb-script` may be available in pkgsrc, `PKGPATH=sysutils/nbase` for any`OPSYS != FreeBSD`
* The following "Code Snippets" **may not be suitable for updates to bmake**

System Concerns
* Genr'l Considerations - System Concerns
    * The pkg _Base System_ Libraries (in effect - to borrow a term from genr'l BSD systems development)
        * OpenSSL/Other SSL
        * zlib
        * [...]
        * C++ lib; libunwind (GPL or LLVM); ...
        * [...]
    * pkg `USE_NATIVE` and `USE_PKGSRC` options
    * KRB5, ...
* Possible Causes of Build Failure (Speculative)
    * pkg conflicts (base system - configuration changes) (failure stage: `install`)
    * pkg development => nondeterministic system behaviors (build system, runtime system)
        * build failure during `configure`
        * build failure during `link`
        * build failure during `package` (staged files & pkg `PLIST`)
        * pecularities after installation (bytecode linkage conflicts/other)
* Genr'l Configuration Changes => Testing and Q/A
* pkg Base System Configuration Changes (Some) => pkg system rebuild

----
## Build Environment - Code Snippets


**Code Snippet: Logged Build For Inline Update Under Single PKGPATH with FreeBSD script**
~~~~
script /usr/pkg/maint/build_log/build_$(bmake -D.MAKE.EXPAND_VARIABLES -V DISTNAME)_$(date "+%FT%HM%z").log \
    bash -c 'bmake ${BMAKE_OPTS} clean build package ${BMAKE_ARGS} || exit $?; \
    PKG=$(bmake -D.MAKE.EXPAND_VARIABLES -V PKGBASE) && \
    PKG_F=$(bmake -D.MAKE.EXPAND_VARIABLES -V PKGFILE) && \
        { if pkg_info -e ${PKG} > /dev/null; then \
            echo "#-- Delete ${PKG}"; \
            pkg_delete -f $PKG; \
          fi; \
          echo "#-- Install from $PKG_F" && \
          pkg_add ${PKG_F}; } && \
     bmake clean'
~~~~

----

## Tools Environment - Code Snippets

**Code Snippet: The `xscript` cmd v0.3**

* A `script` for Non-FreeBSD Hosts - FreeBSD-like cmd syntax + verbose build information (using uname, pwd, date)
* Shell-quoted output of the provided shell cmd, using the GNU BASH internal `printf %q` cmd. in lieu of `printf(1)` (requires GNU bash)
* Calls `${SCRIPT}` or by default, `nb-script`, in a sub-shell - via shell `exec`\
* **Development:** [`lscript`](https://github.com/thinkum-sys/mk_sysroot/blob/master/src/main/sh/sh_usr/lscript) at [`thinkum-sys/mk_sysroot`](https://github.com/thinkum-sys/mk_sysroot)

~~~~
#!/usr/bin/env bash

## xscript v0.3 - partial emulation for FreeBSD script(1)

_script() {
  local OUTF="$1"
  shift

  exec ${SCRIPT:-nb-script} -f \
	-c "echo \"#-- $(printf "%q" "$*")\"; echo -n '#-- '; uname -a; echo -n '#-- '; pwd; echo -n '#-- '; date; $*" \
	"${OUTF}"
}

_script "$@"
~~~~