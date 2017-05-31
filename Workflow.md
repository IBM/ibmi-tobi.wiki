# Workflows

There are countless devlopment workflows possible using Git and Bob; due to Git's flexibility, workflows can be customized to fit almost any requirement.

<!-- TOC depthFrom:2 -->

- [Git workflows](#git-workflows)
- [Bob workflows](#bob-workflows)
- [Example code change workflow](#example-code-change-workflow)

<!-- /TOC -->

## Git workflows

_[Comparing Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)_ is highly recommended to give an idea of how Git can be used with a team of developers.  It is likely that the [Centralized Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#centralized-workflow) will work well for software used in-house without the need for distinct product versions, while the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow) will be more appropriate for development shops that ship and maintain separate product versions.

## Bob workflows

There are many ways to structure the build environment, depending on the type of project, number of developers, and degree of desired flexibility.  This is what the S4i Systems developers are doing:

* The Feature Branch Workflow is used with Git for managing code changes.
* Software releases are tagged in Git so it is known what code snapshot shipped to customers.
* RDi and the Bob client tools are used to edit code on PCs and build on IBM i.
* On the IBM i, a standardized directory structure and library naming scheme is used.
   * Directory `/Build` exists in the IFS to house Bob components and source code for all projects.
   * Directory `/Build/Bob` contains a Git clone of the Bob project, and can be updated with a simple `git pull` command.
   * Product directories exist in `/Build`, one for each product (e.g., `/Build/express-xp`, `/Build/dasd-plus`, etc.)
   * Developer project directories exist in each product directory, named after the developer, as many as they'd like (e.g., `/Build/express-xp/jeff`, `/Build/express-xp/jeff2`, etc.)  Sometimes one directory is sufficient, sometimes it's helpful to build to a one-off directory.  This is where developers push their code for compiling during the development process.
   * Optionally, product release directories contain release-level source code to build shipping objects (e.g., `/Build/express-xp/release`).  It is not critical to maintain a pristine release directory because Git allows you to restore this directory to any point in time, and Bob provides consistent object builds.
   * Build libraries (the libraries that Bob compiles objects to) are named `B_` followed by a product abbreviation and developer name/initials: `B_XP_JEFF`, `B_XP_JB1`, etc.  This way they are easily reviewed or cleaned up with a simple `WRKLIB B_XP_*` command.
* When a developer wants to test code changes, he/she selects the `Push to IBM i and Build all` item from the RDi `External Tools` toolbar button.  Code is quickly sent to his/her developer project directory and compiled to a build library.  Compiler spool files are returned to the project `Logs` directory in RDi.

## Example code change workflow

Here is an example of the steps a developer would go through to make a code change using the Feature Branch Workflow with Bob.

1. Pull the latest changes from the central repository, to get the developer's local repository up to date.
1. Create a new branch in Git for the work about to be done, naming it something like `issue-3464` or `capitalize-user-name`.
1. Make code changes to local source files.
1. Push changed code to the developer's personal build directory on the IBM i and build the relevant objects to a build library.
1. Test changes.
1. If doing code reviews, create a pull request so that teammates can review the changes and make comments.  When accepted, the branch is merged into the master branch on the central repository.
1. If not doing code reviews, merge the branch into the local master branch, push the local master branch to the central repository, then delete the local branch.
1. When shipping a new product version, tag that commit point with the version number so it can be easily returned to when debugging customer issues or issuing software patches.