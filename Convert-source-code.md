# Convert source code for use with Better Object Builder

Bob requires source code to reside in the Integrated File System.  This enables it to be version controlled with Git and edited with standard PC code editors.

Copy your code to the IFS in whatever fashion you'd like, as long as the code:

* is in ASCII
* has LF line endings
* has had the leading date and SEU sequence number fields removed
* has had trailing blanks removed
* has filenames ending with appropriate file extensions (`.PF`, `.CLLE`, `.RPGLE`, etc.)

If RDi is used and the Bob RDi integrations are installed, then RDi can be used to do the conversion:

1. In RDi, from the Remote System Explorer view, select the source members to convert, right click on them and choose `Copy`.
1. Navigate to the destination directory on the local PC (e.g., `C:\Users\user_name\Develop\Source\my-project`), right click on the directory and choose `Paste` (create the directory if necessary).
1. Switch to the Project Explorer view and add the new directory just copied to a new project of type `General->Project`.
1. Select the newly-created project in the Project Explorer view, then select Run -> External Tools -> 'Clean' source file(s).

RDi converts source members to properly-named ASCII source files.  The `Clean source file(s)` tool fixes line endings and removes the SEU fields and trailing spaces.