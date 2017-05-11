This page describes the contents of the `.buildsettings` file.

## Overview
A locally-store directory of related source code is considered a _project_ by Eclipse (and thus RDi).  You will likely spend most of your code-writing time in RDi's Project Explorer view.

IBMiMake's client tools creates a `.buildsettings` file in each project directory to store its settings.  Individual settings are actually shell variables, so they are in the format `setting="some value"`.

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
The location on your PC of the RDi project.  Put another way, the location of the project's source code.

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

Note that the path must end with a slash.
