# How to create a Bob makefile

This page documents how to create a _makefile_, which is a text file that tells Bob and GNU Make how to build your code.

<!-- TOC depthFrom:2 -->

- [Overview](#overview)
- [Makefile layout](#makefile-layout)
- [Creating a makefile](#creating-a-makefile)
    - [Header section](#header-section)
    - [Object List section](#object-list-section)
    - [Rules section](#rules-section)
- [A note about dependencies](#a-note-about-dependencies)

<!-- /TOC -->

## Overview

Better Object Builder uses GNU Make to determine what code needs to be compiled.  Make takes as input a _makefile_, which tells it what objects should be compiled, what source code they need, and what other objects they are dependent on.  Some of this is written by you, and some is gleaned by Bob.

By itself, Make has no concept of ILE objects, and doesn't know how to compile an RPG module or bind together a service program.  Better Object Builder provides that functionality in the form of a general purpose makefile called `IBMiMake`, which contains all the special instructions for building various types of IBM i objects, while letting users override certain compile parameters.  Each of your project makefiles will contain a statement that tells Make to include `IBMiMake`'s functionality.  That way, when your makefile says "build module XY1001 from source file XY1001.RPGLE", Make will know how to do that.

Each of your projects will have its own makefile specific to that project's objects.

## Makefile layout

A Bob project makefile consists of three sections: a header area that imports the generic `IBMiMake` makefile and defines some object type targets, an object list area where you specify each object that should get built, and a rules area that defines dependency information and custom compile settings for each object.

## Creating a makefile

You are about to create a makefile to describe the objects Bob should build.  If a project directory doesn't yet exist, create one now.

Start a new makefile for your project by copying `Makefile.sample` from the Bob folder into your project directory, then rename it `Makefile`.  Open it in any text editor.  (For a better experience, use an editor that can syntax color makefiles, such as [Notepad++](https://notepad-plus-plus.org) (Windows), [BBEdit](https://www.barebones.com/products/bbedit) (Mac), or [Visual Studio Code](https://code.visualstudio.com) (both).  All are free to use or have unlimited trial periods.)

### Header section

The header section should not be altered.  It contains code that imports the IBMiMake generic makefile, defines the `all` target to build all objects, and sets up some object type dependencies.

### Object List section

The Object List section is where you list out each object Bob should build, grouped by object type and separated by spaces.  Object names are specified as they appear from the Integrated File System (IFS), so program names end in `.PGM`, files end in `.FILE`, etc.  All object names should be in upper case.  For ease of maintenance, it is recommended that the objects are listed alphabetically.  Here's an example of part of an Object List section:

```make
PFs: JB001.FILE JB010.FILE

LFs: JB001A.FILE JB001B.FILE JB010A.FILE

MODULEs: JB100.MODULE JB110.MODULE JB120.MODULE JB200.MODULE

SRVPGMs: JB200.SRVPGM

PGMs: JB100.PGM JB110.PGM
```

In this example, Make is told that seven files should be built (three PFs and four LFs), five modules, one service program, and three programs.  We haven't yet told it _how_ to build these objects, only that they exist and should be built.

### Rules section

The Rules section specifies dependency information and custom compile settings.  This is where we tell Bob what source files and other objects are needed to build each object, as well as where we override default compile settings.

To create a rule, first write the object name (with the IFS suffix), followed by a colon and a space.  Then write the name of the object's source file:

```make
JB001.FILE: JB001.PF
```

If the object depends on other objects, add them to the end, separated by spaces:

```make
JB001A.FILE: JB001A.LF JB001.FILE
```

Defined above is logical file `JB001A.FILE`.  It is compiled from source code `JB001A.LF`, and it _depends_ on physical file `JB001.FILE`.  Specifying dependencies is important, for this is what causes the logical file to automatically get recompiled when source code for its dependent physical file changes.

Continuing with our example makefile:

```make
JB001.FILE: JB001.PF

JB001A.FILE: JB001A.LF JB001.FILE

JB001B.FILE: JB001B.LF JB001.FILE

JB010.FILE: JB010.PF

JB010A.FILE: JB010A.LF JB010.FILE

JB100.MODULE: JB100.RPGLE JB001A.FILE JB001B.FILE

JB100.PGM: JB100.MODULE

JB110.MODULE: JB110.RPGLE

JB110.PGM: JB110.MODULE JB120.MODULE

JB120.MODULE: JB120.CLLE JB010A.FILE

JB200.MODULE: JB200.RPGLE

JB200.SRVPGM: JB200.BND JB200.MODULE
```

Above, we see that module `JB100` is compiled from source file `JB100.RPGLE` and uses two files: `JB001A` and `JB001B`.  We would say that `JB100.MODULE` has three dependencies.  When any of its dependencies change (either logical file or the RPGLE source file), module `JB100` will be automatically recompiled.  Program `JB100` is built from module `JB100`.

Program `JB110` is built from two modules: `JB110` and `JB120`.

Service program `JB200` contains one module, `JB200`, and uses binder language in source file `JB200.BND` to contol its exports and signatures.

Just to drive the point home, when `JB001A.LF` (the source code for file `JB001A`) changes, the following objects will automatically be rebuilt with the next build: logical file `JB001A`, module `JB100`, and program `JB100`.

In summary, for the Rules section, simply specify each object, followed by its dependencies -- one object per line.

## A note about dependencies

In the example above, files were listed as dependencies of RPG modules.  In reality, however, Bob  automatically determines certain dependencies so that you don't need to manually maintain them.  Bob stores these automatically-generated dependencies in directory `.deps`, created in your project directory.  Each time a project is built, dependency definitions in `.deps` are updated for the built objects.

Currently, Bob detects these types of dependencies automatically:

| Source Code Type | Detected Dependencies |
|:-----------------|:-------------|
|Fixed-format RPG | `/COPY` files |
|                 | `/INCLUDE` files |
|                 | F-spec files (Disk, Workstn, Printer) |
|                 | D-spec externally-described files |
| ILE C           | `#include` files |

Detection for more types of source code are being continually added.  Currently on the roadmap are detections for physical files (REF, REFFLD), logical files (PFILE and JFILE), display files (REF, REFFLD, and MSGCON), and printer files (REF, MSGCON).

In short, dependencies that Bob can automatically glean will be specified by Bob in the `.deps` directory.  All other dependencies should be listed by you in the project makefile.