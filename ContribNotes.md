# Remarks - Contributing to `pkgsrc-wip`

Description: _Some notes, in short form,_ concerning port maintenance and new port/pkg development 

## Pathnames, Ports, Prefixes, and Packages - the `PLIST`

* `GENERATE_PLIST` - Synopsis: Generate a `PLIST` for build, from the list of files installed during _staging_
* `PLIST` Files
    * Juxtaposed to using `GENERATE_PLIST`, a formal `PLIST` file may serve to provide for a manner of _Q/A Guard_, for purposes of review across _port revisions_ and _upstream source revisions_
    * Unified `PLIST` file - one `PLIST` for all builds
    * Build-Specific `PLIST` files - may serve as supplemental to entries in a common `PLIST` file; May vary by `OSNAME` or other build-specific feature. Each build-specific `PLIST` filename may be appended to `PLIST_SRC` for build -- example, the `options.mk` for `editors/emacs26`
    * `PLIST_SUBST` in `PLIST` files - variable substitution, configured in mk-files; May be particularly useful, for purposes of _port maintenance_, when a build installs files under a _versioned pathname_; May alternately be of use for providing build-specific information -- e.g an architecture tag -- such that may _vary by build_ but would otherwise share some pathname features, common across builds. Examples include the `PLIST` for `lang/llvm`
    * `PLIST_VARS` in `PLIST` files - conditional evaluation of `PLIST` pathname entries; Examples also available in the `PLIST` for `lang/llvm`
* `PLIST_SOURCE` - May be of use when developing variants of a port; Example, `wip/emacs-nox11-git` may reuse the `PLIST` file from `wip/emacs-git` by way of a relative `PLIST_SOURCE` pathname reference
* Usage in `pkgdb`

 
**Additional Remarks**

* *Of some possible concern when testing a new port for `pkgsrc-wip`:* When `GENERATE_PLIST` is configured, then if the `DESCR` file does not exist during `bmake package` the build may fail. This should not be an issue when testing a new port with an existing `DESCR` file.

## Using pkgsrc buldlink3

[very useful for port maintenance]

* Common Features - Providing an abstraction on conventional `DEPENDS` syntax, in application of mk-file variables names sharing a common/well-known syntax; Providing for additional port-specific buildlink behaviors, as per each port's `buildilnk3.mk` 
* Versioned dependencies and buildlink3
* "Dependency Kind" and buildlink3 _vis a vis_ `DEPENDS`, `TOOL_DEPENDS`, `BUILD_DEPENDS`, and furthermore `TEST_DEPENDS` specification

## Using `SUBST_CLASSES`

* Numerous examples avl. in the pkgsrc ports system

**Additional Remarks**
* Any mk-special and shell-special characters may need specific escaping, when used in a `SUBST_SED` string. Examples: The dollar currency sign "$", as a mk-special character, may be escaped in a Makefile as `$$`; The apostrophe "!", as a shell-special character, may present some number of difficulties if used in `SUBST_SED` such that one may wish to consider using a patch file, alternately.

## Using patchfiles

* pkg-patchfiles and dist-patchfiles; the `patches` directory and `fetch`
* the `distinfo` file -- see also, `make distinfo`
* patch file application, for the build system

**Additional Remarks**

Any pkg-patchfiles, such as may be provided under the `patches` subdirectory within a port system _port directory_, should be named with a syntax matching the prefix 'patch-' or the patch may be missed during `do-pkgsrc-patch`. 

## General Process

* Fetch, Extract, Patch, Configure, Build, Stage, Package, Install
* Reification may vary by port

## Testing Process

[TBD]

## Further Remarks

* Installing the distsrc `COPYING` file - trivial to script