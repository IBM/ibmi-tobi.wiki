Some software needs to be installed on the IBM i before Bob can be used to compile software.

_Note: Some of these steps are currently somewhat intricate.  We expect installation will become easier with time -- in part due to improvements IBM is making in installing PASE programs, and also because some of these steps can be automated._

<!-- TOC -->

- [Install PASE](#install-pase)
- [Install IBM i Open Source Technologies](#install-ibm-i-open-source-technologies)
- [Install the OpenSSH daemon](#install-the-openssh-daemon)
    - [Make Bash the default shell](#make-bash-the-default-shell)
    - [Work around Git certificate verification](#work-around-git-certificate-verification)
- [Install GNU tools](#install-gnu-tools)
- [Set the system path](#set-the-system-path)

<!-- /TOC -->

## Install PASE
The build system uses Unix and GNU tools which run inside of PASE, so PASE must be installed, if it already isn't.

https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzalf/rzalfinstall.htm

## Install IBM i Open Source Technologies
IBM provides a licensed product and PTFs that install ported versions of some tools used by Bob, such as Bash, rsync, and (optionally) curl.  The installation process is a little confusing, but in general the 5733-OPS licensed product is installed first to install product placeholders, and then 5733-OPS PTFs are applied to install the actual content.

IBM provides [information and installation instructions](https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/IBM%20i%20Technology%20Updates/page/Open%20Source%20Technologies) for installing 5733-OPS.  It is simplest to follow IBM's recommendation and install all options, even if you don't plan to use everything, but at the very least install options 6 and 7.

When installing the 5733-OPS PTFs, also install PTF [SI64092](http://www-01.ibm.com/support/docview.wss?uid=nas3SI64092), which applies a pertinent fix to the Bash shell.

## Install the OpenSSH daemon
OpenSSH is an open source implementation of the SSH protocol, and is used by Bob to provide a secure connection between PC and IBM i so that source files can be transferred and remote commands issued.  From the [OpenSSH website](https://www.openssh.com):

> OpenSSH is the premier connectivity tool for remote login with the SSH protocol. It encrypts all traffic to eliminate eavesdropping, connection hijacking, and other attacks.

It is very secure and is included in virtually every Linux distribution worldwide.  IBM provides [information and installation instructions](https://www-356.ibm.com/partnerworld/wps/servlet/ContentHandler/pw_com_porting_tools_openssh) for installing OpenSSH on the i.

After installing, start the server:

```
===> STRTCPSVR SERVER(*SSHD)
```

### Make Bash the default shell

SSH's default shell on the IBM i is the Bourne shell (_see:_ [_IBM PASE for i shells and utilities V7R2_](https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_72/rzalf/rzalfpase.htm)).  We recommend changing this to the [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) shell, because Bash is more user-friendly and feature rich.  To do this, add these lines to the `sshd_config` file:

```shell
# ibm pase for IBM i shell
ibmpaseforishell /QOpenSys/QIBM/ProdData/OPS/tools/bin/bash
```

The location of `sshd_config` varies by OS version.  On V7R2 and higher it is in directory `/QOpenSys/QIBM/UserData/SC1/OpenSSH/etc`.  See [this IBM document](http://www-01.ibm.com/support/docview.wss?uid=nas8N1011555) for details.

The SSH server must be restarted for changes to take effect:

```
===> ENDTCPSVR SERVER(*SSHD)
===> STRTCPSVR SERVER(*SSHD)
```

### Work around Git certificate verification

OpenSSH on the IBM i doesn't ship with SSL certificates, which mean that out of the box, Git is unable to get repositories via HTTPS.  Either certificates must be installed to `/QOpenSys/QIBM/ProdData/SC1/OpenSSL/certs`, which is beyond the scope of this document, or Git can be told not to verify certificates:

```shell
git config --global http.sslVerify false
```

## Install GNU tools
Sed, Gawk, Make, and Grep are required.  As of this writing, the standard IBM versions of these tools lack features, so the GNU versions that Bob uses can be installed via a script on the [YIPS site](http://yips.idevcloud.com/wiki/index.php/PASE/OpenSourceBinaries#perzl).

Go to the YIPS site, download the `download-2.0.tar.zip` file, and follow the instructions to unzip it, copy the .tar file to the IBM i, expand the tar archive, and install the list of packages.  The instructions on that site are a little vague, but there are two updated files (`setup2.sh` and `wwwperzl.sh`) outside of the .tar.zip file that should be copied into the `/QOpenSys/download` directory before running the installer.

Once this is done, and `setup2.sh` has been run, the script can be used to install the GNU tools:

1. Start a shell (`call qp2term` from the i or use `ssh` from PC).
2. `cd /QOpenSys/download`
3. Enter `./wwwperzl.sh` to see its help.
4. Enter `./wwwperzl.sh aix61 list my_package` to see what versions exist of the desired package:
    ```shell
    $ ./wwwperzl.sh aix61 list gawk
    gawk-4.0.1-1.aix5.1.ppc.deps
    gawk-4.0.2-1.aix5.1.ppc.deps
    ```
5. `./wwwperzl.sh aix61 wget my_package` to download the package and its dependencies:
    ```shell
    ./wwwperzl.sh aix61 wget gawk-4.0.2-1
    ```
6. `./wwwperzl.sh aix61 rpm my_package` to install the package and its dependencies:
    ```shell
    ./wwwperzl.sh aix61 rpm gawk-4.0.2-1
    ````

Perform the above steps to install Gawk, Grep, Sed, and Make.  We have been unable to get the 64 bit version of Make (`Make_64`) to work, but the 32 bit version runs perfectly.

_Note:_ IBM has accepted our request to provide native ports of these tools, so this installation step will soon become much easier.  For the time being, however, the Perzl packages are the best way to get GNU tools working on the i.

## Set the system path
The IBM open source and GNU tools have now been installed into directories in the IFS, so those directories need to be added to the shell's path so that the tools can be found.  The method to do this varies depending on the shell in use (IBM i offers Bourne, Korn, and Bash shells).  Following are instructions to set the path in `/QOpenSys/etc/profile`, which gets loaded for all users by the Korn and Bash shells.  Adjust as necessary to work with your default shell.

1. First, create the `profile` file with the appropriate CCSID, if it doesn't exist:
    ```
    ===> qsh cmd('touch -C 819 /QOpenSys/etc/profile')
    ```
2. Copy the following into `/QOpenSys/etc/profile` (using Unix EOL linefeeds, not Windows' CRLF):
    ```shell
    # Stop PASE core dumps
    PASE_SYSCALL_NOSIGILL=ALL:quotactl=EPERM:audit=0
    export PASE_SYSCALL_NOSIGILL
    
    # Set path to find IBM open source ports as well as Perzl AIX binaries
    PATH="/QOpenSys/QIBM/ProdData/OPS/tools/bin:/opt/freeware/bin:${PATH}"
    export PATH
    ```

Installation of IBM i prerequisites are now complete. :-)