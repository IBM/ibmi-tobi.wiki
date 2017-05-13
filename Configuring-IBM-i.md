Some software needs to be installed on the IBM i before IBMiMake can be used to compile software.

## Install PASE
The build system uses \*nix and GNU tools which run inside of PASE, so PASE must be installed, if it already isn't.

https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzalf/rzalfinstall.htm

## Install IBM i Open Source Technologies
IBM provides a licensed product and PTFs that install ported versions of some tools used by IBMiMake, such as Bash, rsync, and (optionally) curl.  It's a little confusing, but in general the 5733-OPS licensed product is installed first to install placeholders, and then 5733-OPS PTFs are installed to install the actual content.

[Information and installation instructions](https://www.ibm.com/developerworks/community/wikis/home?lang=en#!/wiki/IBM%20i%20Technology%20Updates/page/Open%20Source%20Technologies) for installing 5733-OPS.  It is simplest to follow IBM's recommendation and install all options, even if you don't plan to use everything.

## Install GNU tools
Sed, Gawk, Make, and Grep are required.  As of this writing, the standard IBM versions of these tools lack features, so the GNU versions can be installed from the Perzl site.  See: https://s4isystems.atlassian.net/wiki/display/~JBerman/PASE.

## Install the SSH daemon
https://www-356.ibm.com/partnerworld/wps/servlet/ContentHandler/pw_com_porting_tools_openssh

After installing, start the server: STRTCPSVR SERVER(\*SSHD)
