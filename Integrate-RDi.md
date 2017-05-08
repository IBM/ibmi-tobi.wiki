This page documents how to configure RDi to work with IBMiMake.

# Install Cygwin (only if running Windows)
The scripts that connect RDi with the build system are Bash shell scripts, so Windows users need to install something to give them Bash.  As of the time of this writing, Windows 10 does have a Linux subsystem, but it doesn't yet support running a Bash command from a background process.  We have had good results with Cygwin, which is a free Linux implementation that runs on Windows.

[Download Cygwin](https://cygwin.com/install.html) and perform just a basic install.  When selecting packages, add the _nano_, _openssh_, and _rsync_ packages.  There are several package options for each of these, but just select the actual package and not options that sound like "debug", "Devel", or "Libs".

# Generate and install RSA keys
RSA private/public key authentication is used by the scripts to connect to the IBM i without requiring a password every time they connect.  The `ssh-keygen` command will be used to generate the pair of keys; the private key will be used by the client-tools scripts, while the public key will be copied to the i.

1. If you already have a pair of RSA keys and want to use them to connect to the i, skip ahead to step 4.
1. Launch a Bash shell ("Terminal.app" on macOS or "Cygwin64 Terminal" on Windows).
1. Type `ssh-keygen -t rsa -C "your_email@s4isystems.com"`. Press Enter to accept all the defaults (do not create a passphrase or you'll have to enter it each time the key is used).
1. The command will tell you where your new keys have been stored (e.g., `/home/jberman/.ssh/`).  The public key needs to be copied to the i and you may wish to move the private key to somewhere more convenient, if, for example, it currently resides inside the Cygwin drive or if you already have a personal private key in the `.ssh` directory and you want this one to live elsewhere.
   1. If you wish to relocate your _private_ key, simply move the `id_rsa` file that was just created to the desired location, via Windows Explorer or equivalent.  If you created a key solely to connect to the i, you may wish to place it in a directory called `.ssh` in your development folder on your PC (for example, `\Users\your_name\Develop\.ssh\id_rsa`).
   1. The _public key_, `id_rsa.pub`, needs to be copied into a file on the i called `authorized_keys`.  If this is your only public key then it is as simple as placing the `id_rsa.pub` file onto the i in directory `/home/your_userid/.ssh`, and then renaming it to `authorized_keys`.  If an `authorized_keys` file already exists at that location, simply copy the `id_rsa.pub` file to the i, start Qshell, and issue a command like the following to append the contents of the public key to the authorized_keys file:

      `cat /home/your_userid/.ssh/id_rsa.pub >> /home/your_userid/.ssh/authorized_keys`

      Note: According to [this document](http://www-01.ibm.com/support/docview.wss?uid=nas8N1012709), certain permissions need to be set on the .ssh directory and the authorized_keys file.  These commands are known to have worked (of course, substitute in your user profile name):

      ```
      chmod go-w /home/jberman
      chmod go-rwx /home/jberman/.ssh
      chmod go-rwx /home/jberman/.ssh/authorized_keys
      ```
1. Restart the SSH server: `ENDTCPSVR SERVER(*SSHD)`, `STRTCPSVR SERVER(*SSHD)`
1. Test the keys.  From within a Bash shell (such as "Cygwin64 Terminal"), enter: `ssh user@hostname -i /cygdrive/c/Users/username/.ssh/id_rsa`.  Substitute your username and the location of your id_rsa file, of course.  If you successfully connect to the i without needing to enter a password, everything is working correctly.

# Install IBMiMake client scripts
The ibm-i-make project (https://github.com/s4isystems/ibm-i-make) contains a `Client-tools` directory that contains scripts for running on a PC or Mac.  Copy the `Client-tools` directory to somewhere on your computer (e.g., `C:\Users\your_name\Develop\ibm-i-make\Client-tools` [PC] or `~/Develop/ibm-i-make/Client-tools` [Mac]).

# Import the external tools definitions into RDi
The mechanism we use in RDi to interface with the build system is an Eclipse feature called External Tools.  It looks like this:
![](https://cloud.githubusercontent.com/assets/5559959/25728689/8933bb10-30e5-11e7-80f2-db5aa033f961.png)

External tools allow us to create RDi menu items that call our own programs (the Client-tools scripts).  IBMiMake external tools definitions have been created and exported to export files, which need only to be imported back into RDi.  The exported files are included in the Client-tools directory.
To import the tool definitions, choose `File→Import...` in RDi, select `Launch Configurations` from the `Run/Debug` tree item, and click `Next`:

![](https://cloud.githubusercontent.com/assets/5559959/25734359/c2c0acfe-3116-11e7-92be-5e2fd9c4ddd7.PNG)

From the `Import Launch Configurations` window, click the `Browse` button and navigate to the `Client-tools/RDi external tools` directory, then click `OK`:

![](https://cloud.githubusercontent.com/assets/5559959/25728703/9b7a296c-30e5-11e7-8400-d2af0aaf82ff.png)

Make sure the `RDi external tools` checkbox is selected, and click `Finish`:

![](https://cloud.githubusercontent.com/assets/5559959/25728714/9e347bf8-30e5-11e7-8d40-c46887461078.png)

The imported definitions will now appear in the `Run→External Tools` menu option and the External Tools toolbar menu.  You may wish to reorder them, via `Run→External Tools→Organize Favorites...`"

![](https://cloud.githubusercontent.com/assets/5559959/25728716/a14af542-30e5-11e7-8251-180e99a8cac1.png) <!-- .element height="25%" width="25%" -->

# Define external tools variables
Instead of hard-coding path names, the external tools definitions use Eclipse variables to give the developer greater flexibility.  These variables cannot be exported, so they need to be manually entered.
Choose `Run→External Tools→External Tools Configurations...`, and then select one of the external tool definitions that was just imported: