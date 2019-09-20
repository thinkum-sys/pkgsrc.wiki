Towards a Concept of Variants in Software Component Builds with pkgsrc
======================================================================

## Introduction - Remarks

* General Overview
    * The pkgsrc ports system - Introduction (refer to introduction section, in [Notes:Docs](./Notes:Docs))
        * Supplemental Concepts
            * **Port** as a _Build System Source_ Component, generally applicable as pursuant to software package _building_, software package _distribution_, installation, Q/A (NB, see also: Development support for pkgng in pkgsrc)
            * **Package** as a generalized bundle of bytecode, system resource files, user-callable bytecode execuables and/or scripts, documentation resources, desktop presentational resources, ... and _packaging system resources_ (TBD: Variance for package system resources, in pkgsrc installations, if using pkgng)
    * Python Support in pkgsrc - Towards a Userspace Perspective
        * Python 2.7
        * Python 3.x
    * Python Support in pkgsrc - System Orchestration with pkgsrc mk-files
        * `MULTI` (Overview TBD)
        * Port System Configuration for Host Systems Management - `PYTHON_VERSION_DEFAULT`
        * Port System Configuration for Port Systems Management
            * Port Dependency Specifications in pkgsrc (syntax and semantics)
                * Generalized Parameters - `DEPENDS`, `TOOL_DEPENDS`, `BUILD_DEPENDS`, furthermore `TEST_DEPENDS`
                * Whether `TOOL_DEPENDS` or `BUILD_DEPENDS` - Considerations for Cross-Compile Builds
            * The pkgsrc Buildlink 3 Subsystem
                * General Overview - Dependency Management for Ports; Some syntax similar to other generalized dependency specifications
                * Defining a buildlink3.mk in a port
                * Using buildlink3.mk in other ports
                * buidlink3 in pkgsrc system mk-files
            * Specialized Support for Python Source Components in pkgsrc, _vis._ `PYDISTUTILSPKG`
        * Package analysis - `MULTI` in `+BUILD_INFO`
    * "Some Theory"
        * Platform-Neutral Specification Languages - An Abbreviated History (Simula as an object-oriented system specification language; VDM; OMG MOF, OMG UML; Visual Representation of Specification Models; Programming with Specification Languages; Common Logic; ...)
        * bmake(1) environment as a closure
        * Python as a Compiler
        * Other (non-C/C++) Compiler Systems (Go; Lua; Ruby; Rust; Lisp compiler systems - Scheme/Guile, Scheme/Other, Common Lisp, Emacs Lisp, Lisp/Other; Java - Java Development Kit; Groovy; ... from Interpreter Environment to Bytecode with Smalltalk and/or Forth ...; Bytecode Systems for Web Applications - PHP, Python, ...)
        * Object-Oriented Patterns, Templates, and Application Systems; Generally Algebraic Principles of Symbolic Programming (OO/Other)

----

## Changesets 

TBD - _May Vary by Compiler System_, referencing the general pattern development for **Python support in pkgsrc**

----

## Additional Considerations


* Python in pkgsrc - Usage Cases
    * Python integration for Calibre (`misc/calibre`)
* IDE Integration for pkgsrc builds
    * Generalized Model - Concepts
        * Build System - Services Model (Indep. to any single IDE Process)
        * Build Process Model
        * Component Model - pkgsrc
        * Concerning the Dependency Graph
            * Arc States - Tool Dependency, Build Dependency, Full/Run Dependency, Test Dependency
            * Build Configuration as a Closure - Dependency Graph may change, for some configuration changes
        * Local Data Storage
            * Concept: Caching for invariant port metadata
            * Concept: Caching for configuation-variant port metadata
            * Concept: Caching for similar metadata, for build packages
        * Generalized Site/Network Model
            * Trivial Usage Case: Build to local fileystem, install from local filesystem - pathnames, filesystem permissions, etc.
            * Less-Trivial Usage Case 1: Build to local repository, install from remote repository
            * Less-Trivial Usage Case 2: Build to remote repository, install from remote repository
            * Common Concerns for Remote Repository Management - Remote/Local Identity Management, Resource Usage, Configuration Management, Update Scheduling, Filesystem Mirroring and "Swap-Over," Towards Continuous Availability
    * Build System Implementation - Concepts
        * Scheduling and Application for Build System Processes
        * Systems Management Frameworks - DRMAAv2 (NB: IDL, C reference impl, see also GNOME ORBit, TBD GSS-API support); Slurm WLM
        * Container Frameworks on UNIX Systems - Hypervirt Container Environments (Bhyve, Xen); FreeBSD Jails and/or Linux LXC; Userspace Elements in Docker
        * Build Processes and the UNIX Process Model
            * Interacting with Build Processes
                * Usage Case: Systems Analysis/Diagnosis on event of Build Failure
                * Usage Case: Interactive Build Process Control
             * Non-Interactive Build Processes
    * "Scaling it Down, for Usability" - The Text Editor/Console Environment as an IDE
* Change Management and the pkgsrc bmake(1) environment
* Python at Google, Python at AOSP - `repo` and beyond
