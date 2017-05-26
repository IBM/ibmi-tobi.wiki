# Convert source code for use with Better Object Builder

_To Do: Clean this page up and separate into two sections: command line and RDi_

Bob expects source code to reside on a PC/Mac as standard text files.  This enables it to be version controlled with Git and edited with standard PC code editors.  If your source code currently resides on an IBM i in source physical files, use the following information to get your code ready for use with Bob.

Copy your code to a directory on your computer in whatever fashion you'd like, as long as the code:

* is in ASCII
* has LF line endings
* has had the leading date and SEU sequence number fields removed
* has had trailing blanks removed
* has filenames ending with appropriate file extensions (`.PF`, `.CLLE`, `.RPGLE`, etc.)

If RDi is used and the Bob RDi integrations are installed, then RDi can be used to do the conversion:

1. In RDi, from the Remote System Explorer view, select the source members to convert, right click on them and choose `Copy`.
1. Also in the Remote System Explorer view, navigate to a directory in the IFS (e.g., `/home/user_profile/temp`), right click on the directory and choose `Paste` (create the directory if necessary).
1. Now that RDi has converted the source members to text files, copy them to a folder on your PC (e.g., `C:\Users\user_name\Develop\Source\my-project`).
1. Switch to the Project Explorer view in RDi and add the new directory just copied to a new project (`File` -> `New` -> `Project...`) of type `General->Project`.
1. Select the newly-created project in the Project Explorer view, then select `Run` -> `External Tools` -> `'Clean' source file(s)`.

RDi converts source members to properly-named ASCII source files, and may remove SEU fields.  The `Clean source file(s)` tool fixes line endings and removes the SEU fields and trailing spaces.  Please note that, quite bizarrely, RDi won't properly convert source members if they are pasted directly to a PC/Mac file system.  Using the IFS as an intermediary works around the limitation.