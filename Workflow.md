# Workflows

There are countless devlopment workflows possible using Git and IBMiMake; due to Git's flexibility, workflows can be customized to fit almost any requirement.

_[Comparing Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)_ is highly recommended to give an idea of how Git can be used with a team of developers.  It is likely that the [Centralized Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#centralized-workflow) will work well for software developed by one or two people, while the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow) will be more appropriate for development shops that have more hands touching the code.

## Example workflow

Here is an example of the steps a developer would go through to make a code change using the Feature Branch Workflow with IBMiMake.

1. Pull the latest changes from the central repository, to get the developer's local repository up to date.
1. Create a new branch in Git for the work about to be done, such as `issue-3464` or `capitalize-user-name`.
1. Make code changes to local source files.
1. Push changed code to the developer's personal build directory on the IBM i and build the relevant objects to a build library.
1. Test changes.
1. If doing code reviews, create a pull request so that teammates can review the changes and make comments.  When accepted, the branch is merged into the master branch on the central repository.
1. If not doing code reviews, merge the branch into the master branch, and push the local copy of the master branch to the central repository.