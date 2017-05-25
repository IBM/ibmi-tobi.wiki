# How to build a project

This page documents how to use Better Object Builder to build a project.  This can be done either by command line on an IBM i or from within RDi on a PC/Mac.

<!-- TOC depthFrom:2 -->

- [Building from command line](#building-from-command-line)

<!-- /TOC -->

## Building from command line

Since GNU Make runs in the PASE environment, you must start up a PASE terminal to initiate a project build.  This _can_ be done from CL

```
===> CALL QP2TERM
```

but the experience is far more rich when connected via a true terminal (Cygwin64 Terminal, Bash Terminal (Windows 10), Terminal.app (Mac), etc.):

```shell
$ ssh ibmi01
```

True terminal programs allow you to scroll through command history, auto-complete filenames, and more.  The 5250 QP2TERM or Qshell experience is primitive by comparison.

Once logged into a PASE shell, issue the `make` command, passing as arguments the path to the build library and the path to the project's makefile:

```shell
make all OBJPATH:='/QSYS.LIB/BUILDLIB.LIB' -f /Build/project1/Jeff/Makefile
```

Let's deconstruct that command.

`make all`
:   Invoke the `make` command and tell it to build the entire project, by using a build goal of `all`
