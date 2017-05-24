# How to create a Bob makefile

This page documents how to create a _makefile_, which is a text file that tells Bob and GNU Make how to build your code.

<!-- TOC -->

- [How to create a Bob makefile](#how-to-create-a-bob-makefile)
    - [Overview](#overview)

<!-- /TOC -->

## Overview

Better Object Builder uses GNU Make to determine what code needs to be compiled.  Make takes as input a _makefile_, which tells it what objects should be compiled, what source code they need, and what other objects are they dependent on.  Some of this is written by you, and some is gleaned by Bob.

By itself, Make has no concept of ILE objects, and doesn't know how to compile an RPG module or bind together a service program.  Better Object Builder provides that functionality in the form of a general purpose makefile called `IBMiMake`, which contains all the special instructions for building various types of IBM i objects, while letting users override certain compile parameters.  Each of your project makefiles will contain a statement that tells Make to include `IBMiMake`'s functionality.  That way, when your makefile says "build module XY1001 from source file XY1001.RPGLE", Make will know how to do that.

A Bob makefile consists of three sections: a header area that imports the generic `IBMiMake` makefile and defines some object type targets, an object list area where you specify each object that should get built, and a rules area that defines dependency information and custom compile settings for each object.