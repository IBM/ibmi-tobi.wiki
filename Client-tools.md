This page describes the contents of the Client-tools directory.

<!-- TOC START min:1 max:3 link:true update:true -->
  - [Overview](#overview)
  - [The client tools scripts](#the-client-tools-scripts)
    - [Edit build settings.sh](#edit-build-settingssh)
    - [Clean source files.sh](#clean-source-filessh)
    - [Push to i.sh](#push-to-ish)
    - [Make all.sh](#make-allsh)
    - [Push to i and Make all.sh](#push-to-i-and-make-allsh)

<!-- TOC END -->

## Overview
The IBMiMake client tools are a set of shell scripts that allow source code to be edited on a local PC or Mac and pushed to the i to be built, eliminating the need to sign onto the i to issue build commands.  They are primarily designed to be integrated with the Rational Developer for i (RDi) IDE, but as they are largely free standing it is likely that they could be called from other code editors as well.

In a nutshell, the client tools provide the following functionality:

* Configuring the client tools.
* Cleaning recently-imported source code to allow it to become standard source text files that work with the build system.
* Pushing source code to a build directory on the IBM i.
* Kicking off an IBMiMake build on the IBM i.

## The client tools scripts
Following is a high-level description of each user-callable script that exists in the Client-tools directory and instructions for use.  For more details, see the actual code.  All are Bash scripts.

### Edit build settings.sh
When called, [this script](../blob/master/Client-tools/Edit%20build%20settings.sh) opens the project's [`.buildsettings` file](Build-settings-file) in the `nano` text editor so client tools settings can be configured.  The individual settings are actually shell variables, so they are in the format `setting="some value"`.

Nano is a popular \*nix command-line editor.  Use the arrow keys (not the mouse) to move the cursor.  Type control-x, then Enter to save your changes.

### Clean source files.sh
When source code is converted from source physical file members to text files, they may not be in a proper state, depending on the tool used to do the conversion.  Lines may be padded with spaces (a holdover from fixed-width source files), prefixed with SEU sequence numbers and date fields, and terminated with Windows-style CRLF line endings.

The `Clean source files.sh` script cleans either a single file or directory of files by doing the following:

* Removing the SEU sequence numbers and date fields from the beginning of each line, if they exist.
* Converting Windows-style CRLF line endings to PASE-appropriate LF endings.
* Removing trailing spaces from each line.

#### Using in RDi
1. Switch to the Project Explorer view
2. Select either a single file or the project name (to clean all files in the project).
3. Acces either the `Run -> External Tools -> 'Clean' source file(s)` menu bar item or select `'Clean' source file(s)` from the `Run external tools` toolbar button.

Status information will appear in the Console view as files are cleaned, and statistics will be presented when cleaning is complete.

### Push to i.sh


### Make all.sh


### Push to i and Make all.sh
