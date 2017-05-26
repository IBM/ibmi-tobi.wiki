# Preparing and updating a project for use

This page describes the steps you take to get source code onto your PC, define it to RDi as a project, and configure Bob build settings.

<!-- TOC depthFrom:2 -->

- [Overview](#overview)
- [Get source code onto your PC](#get-source-code-onto-your-pc)
- [Define an RDi project](#define-an-rdi-project)

<!-- /TOC -->

## Overview

When using RDi and Bob to edit and build your code, your code is brought into RDi as a _project_.  A project is basically a directory of source files, plus some RDi and Bob metadata.  Before Bob can build your project, it needs to be told where the project's source code should be pushed to on the IBM i, and what library should receive the compiled objects.

## Get source code onto your PC

If this is a new project with no source code yet, simply create a directory to hold the future source files.

If your source code already exists on the IBM i in source physical file members, they need to be [converted](convert-source-code) into ASCII text files and brought to a directory on your PC.

If your project exists in a Git repository and you want to work on it for the first time, clone the repository to a directory on your PC, either by using a graphical Git client or by command line.  As an example, let's clone the Better Object Builder repository into a source code folder via command line.

```shell
$ cd Source
$ git clone https://github.com/s4isystems/Bob.git
```

The Bob project contains a sample project in a subdirectory named `sample-project`.  For demonstration purposes, let's use that for our project.

## Define an RDi project

Now that you have a directory of source code on your PC, add it to RDi as a project.

1. In RDi, select the Project Explorer view.

    ![](images/eclipse-project-explorer.png)

1. Select `File` -> `New` -> `Project...`, choose type `General` -> `Project`, and click `Next`.

    ![](images/eclipse-new-project-1.png)