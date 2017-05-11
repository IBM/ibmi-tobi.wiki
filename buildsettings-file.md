This page describes the contents of the `.buildsettings` file.

## Overview
A directory of related source code is considered a _project_ by Eclipse (and thus RDi).  You will likely spend most of your code-writing time in RDi's Project Explorer view.

IBMiMake's client tools creates a `.buildsettings` file in each project directory to store its settings.  Individual settings are actually shell variables, so they are in the format `setting="some value"`.

Build settings can be configured by running `Edit build settings.sh`, which is done in RDi via `Run -> External Tools -> Edit build settings`.

## Client tools build settings fields
Following are descriptions of the various `.buildsettings` fields.

#### system
The network name of the IBM i on which the project should build.  This is the name by which the PC can access the i, such as by an `ssh` command.

_Example:_

```bash
system=DEV01
```

#### user
The IBM i user profile with which client tools should connect to the i.

_Example:_

```bash
user=JBERMAN
```

#### localSourceDir
The location of the project's source code on your PC.  Put another way, the location of the RDi project directory.  The path must end with a slash.

**Special note for Windows:**  
Because the client tools are Bash scripts, this path needs to be from a Bash point of view.  If using Cygwin, this means specifying the path to get to your source code from inside the Cygwin "container", which means the path will likely start with `/cygdrive/c/`, which is how Cygwin references the `C:` drive.  As an example, `/cygdrive/c/Users/jberman/Documents` is the Cygwin equivalent to Windows' `C:\Users\jberman\Documents`.  Note that \*nix paths use forward slashes.

_Windows example:_

```bash
localSourceDir="/cygdrive/c/Users/jberman/Develop/Source/my-project/"
```

_Macintosh example:_

```bash
localSourceDir="~/Develop/Source/my-project/"
```

#### remoteSourceDir
The location of the build directory on the IBM i.  This is where code will actually be compiled from, and is also the directory on the i that will receive the project's source code when it is pushed from your PC.

_Example:_

```bash
remoteSourceDir="/Build/my-project/jeff"
```

#### buildLib
The library on the IBM i in which objects will be compiled.  This is the goal of the entire build system -- the location of your built product.

_Example:_

```bash
buildLib=MYPROJLIB
```

#### makefile
The name of the makefile that should be used to build the project.  This is not the generic IBMiMake makefile that contains recipes for building _types_ of objects -- this is the project-specific makefile located in the project source code directory that lists out each object in your project plus its source code and dependencies.

_Example:_

```bash
makefile=Makefile
```

#### privateKey
The location of the private key file that will be used to authenticate connections to the IBM i.  The file can be located anywhere, but it is customary for it to reside in a directory called `.ssh` in a user directory (e.g., `C:\Users\jberman\.ssh`).

Instructions for creating a private key are [here](Integrate-RDi.md#generate-and-install-rsa-keys).
