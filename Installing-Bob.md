# How to install Better Object Builder

<!-- TOC depthFrom:2 -->

- [Install IBM i prerequisites](#install-ibm-i-prerequisites)
- [Install Better Object Builder](#install-better-object-builder)
    - [Copy Bob to the IFS](#copy-bob-to-the-ifs)
    - [Set the IBMIMAKE environment variable](#set-the-ibmimake-environment-variable)
    - [Install helper tools](#install-helper-tools)
- [Build the sample project](#build-the-sample-project)

<!-- /TOC -->

## Install IBM i prerequisites
Some software needs to be installed on the IBM i before Bob can be installed.  Please follow the [instructions to install prerequisites](Installing-IBM-i-prerequisites) before continuing here.

## Install Better Object Builder

Installation of Bob consists merely of copying the Bob folder into a directory in the IFS, setting an environment variable to point to its location, and issuing some commands to install helper tools.

### Copy Bob to the IFS

The [Bob folder](https://github.com/s4isystems/Bob) needs to be copied to a directory in the IFS.  It doesn't matter where, but a good option is to create directory `/Build` and place it in there, alongside all the other projects that will be built.  This results in a folder structure like this:

```
/Build
/Build/Bob
/Build/your-project-1
/Build/your-project-2
```

Copy Bob to this directory either via Windows Explorer (PC) or Finder (Mac), or by cloning the project (if Git is installed):

```shell
$ mkdir /Build
$ cd /Build
$ git clone --recursive https://github.com/s4isystems/Bob.git
```

### Set the IBMIMAKE environment variable
Bob looks for an environment variable named IBMIMAKE to tell it the location of its IBMiMake makefile, which resides in the Bob folder installed in the previous step.  When the IBM i prerequisites were installed, a `/QOpenSys/etc/profile` file was [created and populated](Installing-IBM-i-prerequisites#set-the-system-path).  Add the creation of the environment variable by copying the following into the `profile` file:

```shell
# Set environment variable for Bob build system
IBMIMAKE='/Build/Bob/IBMiMake' # Location of IBMiMake makefile
export IBMIMAKE
```

### Install helper tools

Included in the Bob folder is source code for CRTFRMSTMF, a tool to help compile source code in the IFS for objects that normally don't allow this; and ExecWthLib, a tool that executes a command after adding a library to the library list.  Compile them into library `BOBTOOLS`:

```shell
===> CRTLIB LIB(BOBTOOLS) TEXT('Bob helper tools')
===> QSH CMD('cd /Build/Bob/crtfrmstmf && /Build/Bob/shelic BOBTOOLS')
===> QSH CMD('cd /Build/Bob/ExecWthLib && /Build/Bob/shelic BOBTOOLS')
```

Hooray!  The Bob build system is now installed.  It can now be used from a command line (QP2TERM or SSH) to compile software.

## Build the sample project

Now that everything is installed and configured, let's build the included sample project.

1. First create a library to build to.

   ```
   ===> CRTLIB LIB(BOBTEST) TEXT('Better Object Builder test project')
   ```

1. Switch to a shell and issue the command to build the sample project.

   ```shell
   $ ssh ibmi01
   $ make all OBJPATH:=/QSYS.LIB/BOBTEST.LIB -f '/Build/Bob/sample-project/Makefile'
   ```

1. You should see output similar to this.

   ```shell
   Using IBMiMake file: /Build/Bob/IBMiMake
   IBMiMake log directory: /Build/Bob/sample-project/Logs/2017-06-02_16.33.17-Fri
   *** Creating PF [TEST01]
   *** Creating LF [TEST01A]
   *** Creating command [BOBTEST]
   *** Creating RPG module [TEST010]
   *** Creating program [TEST010] from modules [TEST010] and service programs []
   
   
   ***
   *** Source directory:   /Build/Bob/sample-project
   *** Target library:     BOBTEST
   *** Compile listings:   /Build/Bob/sample-project/Logs/2017-06-02_16.33.17-Fri
   ***
   ***           * * * * *   B u i l d   S u c c e s s f u l !   * * * * *
   ```

   ```
   ===> DSPLIB BOBTEST
   
                                   Display Library

    Library  . . . . . . :   BOBTEST         Number of objects  . :   6
    Type . . . . . . . . :   PROD            Library ASP number . :   1
    Create authority . . :   *SYSVAL         Library ASP device . :   *SYSBAS
                                            Library ASP group  . :   *SYSBAS
    
    Type options, press Enter.
    5=Display full attributes   8=Display service attributes
   
    Opt  Object      Type      Attribute               Size  Text                 
        TEST010     *PGM      RPGLE                 126976                       
        TEST010     *MODULE   RPGLE                 106496                       
        EVFEVENT    *FILE     PF                     77824                       
        TEST01      *FILE     PF                     61440                       
        TEST01A     *FILE     LF                     61440                       
        BOBTEST     *CMD                              8192                       
                                                                                
                                                                                
                                                                                
                                                                                
                                                                            Bottom
    F3=Exit   F12=Cancel   F17=Top   F18=Bottom                                   
   ```
