# How to install Better Object Builder

<!-- TOC depthFrom:2 -->

- [Install IBM i prerequisites](#install-ibm-i-prerequisites)
- [Install Better Object Builder](#install-better-object-builder)
  - [Copy Bob to the IFS](#copy-bob-to-the-ifs)
  - [Set the character encoding parameters](#set-the-character-encoding-parameters)
  - [Set the target CCSID for compiled objects](#set-the-target-ccsid-for-compiled-objects)
  - [Set the IBMIMAKE environment variable](#set-the-ibmimake-environment-variable)
  - [Install helper tools](#install-helper-tools)
- [Build the sample project](#build-the-sample-project)

<!-- /TOC -->

## Install IBM i prerequisites

Some software needs to be installed on the IBM i before Bob can be installed.  Please follow the [instructions to install prerequisites](Installing-IBM-i-prerequisites) before continuing here.

## Install Better Object Builder

Soon Bob will be a simple yum install, but in the meantime, you can go to the https://github.com/IBM/ibmi-bob/releases/ page and download the latest release and ftp it as a binary file the IFS directory of your choice. 
Then using ssh or QP2TERM just cd into that directory and run this command.  Of course, you should use the name of the rpm file that you uploaded to that directory.

```shell
rpm -i bob-2.1.8-0.ibmi7.4.ppc64.rpm
```

Bob will now be installed into the `/QOpenSys/pkgs/lib/bob` directory. Links will be created from the `/QOpenSys/pkgs/lib\bin` directory which is now in your path, to the necessary executables.  Most notably the `makei` script.


## Build the sample project

Now that everything is installed and configured, let's build a sample project.

1. First create a library to build to.

   ```
   ===> CRTLIB LIB(BOBTEST) TEXT('Better Object Builder test project')
   ```

1. Switch to a shell and get the source from a sample git project

   ```shell
   $ ssh ibmi01
   $ git clone https://github.com/edmundreinhardt/bob-recursive-example
   ```
   If you didn't have git, simply do a `yum install git` to get it.

1. Set an environment variable to point to the library you create
   ```shell
   export lib1=BOBTEST
   ```
1. Run the build using:

   ```shell
   makei all
   ```

1. You should see output similar to this.

   ```shell
   makei all
   makei: Reading from iproj.json
......objlib: BOBTEST
......curlib: BOBTEST
......tgtCcsid: *JOB
......IBMiEnvCmdList:
......preUsrlibl: BOBTEST
......postUsrlibl:

Generating makefile for build variables at /tmp/tmp.BN1W6w3Vl8

>> make -k BUILDVARSMKPATH=/tmp/tmp.BN1W6w3Vl8 COLOR_TTY=false -f /QOpenSys/pkgs/lib/bob/Makefile all
=== Creating PF [SAMREF.PF]
CRTFRMSTMF/crtfrmstmf obj(BOBBUILD2/SAMREF) cmd(CRTPF) srcstmf('/home/REINHARD/bob3/bob-recursive-example/common/SAMREF.PF') parms('AUT() DLTPCT(*NONE) OPTION(*EVENTF *SRC *LIST) REUSEDLT(*NO) SIZE() TEXT('''')')

   ```
* all of the output is stored in `.logs/output.log`
* all of the job logs are gathered in '.logs/joblog.json` and can be viewed with any JSON viewer
* the event files for all compiles are gathered under the `.evfevent` directory
