# The thinkum-sys/pkgsrc Wiki [[origin][pkgsrc-tl-gh-wiki]]

## Overview

This Wiki is developed for the [thinkum-sys fork][pkgsrc-tl-gh] of the [NetBSD pkgsrc ports system][pkgsrc-nb-gh] at [GitHub][github].

The pkgsrc system is described in [The pkgsrc guide][pkgsrc-guide], with further information available via [pkgsrc.org][pkgsrc-org]. NetBSD users may also wish to consult [The NetBSD Guide][nb-guide].

## General Concerns

As with many software systems developed in and around BSD, this fork is maintained and published under the following terms:

> This software is provided by contributors ``as is'' and any express or implied warranties, including, but not limited to, the implied warranties of merchantability and fitness for a particular purpose are disclaimed.  In no event shall the regents or contributors be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, but not limited to, procurement of substitute goods or services; loss of use, data, or profits; or business interruption) however caused and on any theory of liability, whether in contract, strict liability, or tort (including negligence or otherwise) arising in any way out of the use of this software, even if advised of the possibility of such damage.

## Local Branches

### Local Branches in pkgsrc main

The [thinkum][pkgsrc-tl-gh-ref-thinkum] branch of the [thinkum-sys/pkgsrc fork][pkgsrc-tl-gh] is generally following all changes in the [trunk][pkgsrc-nb-gh-ref-trunk] branch of the effective upstream GitHub repository, [NetBSD/pkgsrc][pkgsrc-nb-gh]. Changes developed locally will periodically be published to the [thinkum][pkgsrc-tl-gh-ref-thinkum] branch of [this GitHub repository][pkgsrc-tl-gh]. Inasmuch, changes developed in the effective upstream GitHub repository, [NetBSD/pkgsrc][pkgsrc-nb-gh], will periodically be merged with this [thinkum][pkgsrc-tl-gh-ref-thinkum] branch.

Other branches, generally prefixed with the revision identifier `thinkum`, may be developed locally -- such as for purposes of testing and quality assurance (Q/A) for individual updates to the local [thinkum][pkgsrc-tl-gh-ref-thinkum] branch.

There is no fixed schedule for the duration of these updates.

### Local Branches in pkgsrc-wip

This local repository is maintained in a manner generally similar to the local fork of the pkgsrc main repository, as denoted in the previous.

In a general regard: `NetBSD/pkgsrc-wip@master => thinkum-sys/pkgsrc-wip@thinkum + local_changesets`

### Summary - Local Branches

**The Git reference identifier `thinkum`** may generally be used to refer to the local branches corresponding to the principal _main branch_ of each of the NetBSD [pkgsrc][pkgsrc-nb-gh] and [pkgsrc-wip][pkgsrc-wip-nb-gh] repositories, at GitHub.

**Repository Merge Graph - Thinkum Labs(tm) pkgsrc contrib**

* [`thinkum`][pkgsrc-tl-gh-ref-thinkum] branch, `thinkum-sys/pkgsrc` [repository][pkgsrc-tl-gh]
    * Upstream: [`NetBSD/pkgsrc trunk` branch][pkgsrc-nb-gh-ref-trunk]
* [`thinkum`][pkgsrc-wip-tl-gh-ref-thinkum] branch, `thinkum-sys/pkgsrc-wip` [repository][pkgsrc-wip-tl-gh]
    * Upstream: [`NetBSD/pkgsrc-wip master` branch][pkgsrc-wip-nb-gh-ref-master]

### Documentation - Local Patches

Some changesets in [thinkum-sys/pkgsrc-wip][pkgsrc-wip-tl-gh] may be integrated with changesets in [this repository][pkgsrc-tl-gh]. These integrated changesets should be described, subsequently, at [this Wiki][pkgsrc-tl-gh-wiki]

## Usage

### Local Usage - Thinkum Labs(tm)

This repository fork has been developed principally for purposes of local testing and Q/A, together with the [thinkum-sys fork][pkgsrc-wip-tl-gh] of the [NetBSD pkgsrc-wip ports repository][pkgsrc-wip-nb-gh].  In a manner of a _systems view_, this local testing is conducted in building the [pkgsrc][pkgsrc-org] ports system on Debian and FreeBSD hosts, amd64 architecture. This branch has been tested, locally, on the following releases of those operating systems:

* Debian 10/Debian buster, with host LLVM 7 and pkgsrc LLVM 8 (Main Builds)
* Debian 8/Debian jessie, with host LLVM 4 and host GCC 4.9 (Obsolete) - pursuant to a dist-upgrade to Debian 10 
* FreeBSD 11.2, with host LLVM 8 (Supplemental Builds and Q/A)

### Local Usage - mk_sysroot

Together with the corresponding `wip` repository, this repository fork may be integrated into the [mk_sysroot][mk_sysroot-gh] project.

<!-- reusable markdown hrefs - listed by order of chronlogical occurrence -->
[pkgsrc-tl-gh-wiki]: https://github.com/thinkum-sys/pkgsrc/wiki/
[pkgsrc-tl-gh]: https://github.com/thinkum-sys/pkgsrc/
[pkgsrc-nb-gh]: https://github.com/NetBSD/pkgsrc/
[github]: https://github.com/
[pkgsrc-guide]: http://www.netbsd.org/docs/pkgsrc/
[pkgsrc-org]: https://www.pkgsrc.org/
[nb-guide]: https://www.netbsd.org/docs/guide/en/
[pkgsrc-tl-gh-ref-thinkum]: https://github.com/thinkum-sys/pkgsrc/tree/thinkum/
[pkgsrc-nb-gh-ref-trunk]: https://github.com/NetBSD/pkgsrc/tree/trunk/
[pkgsrc-wip-tl-gh]: https://github.com/thinkum-sys/pkgsrc-wip/
[pkgsrc-wip-nb-gh]: https://github.com/NetBSD/pkgsrc-wip/
[pkgsrc-wip-tl-gh-ref-thinkum]: https://github.com/thinkum-sys/pkgsrc-wip/tree/thinkum/
[pkgsrc-wip-nb-gh-ref-master]: https://github.com/NetBSD/pkgsrc-wip/tree/master/
[mk_sysroot-gh]: https://github.com/thinkum-sys/mk_sysroot/
