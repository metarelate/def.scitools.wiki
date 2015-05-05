In order to maintain an adapted version of the registry software, ready to build and package, a small number of code changes are required prior to compilation.

This work flow describes how these changes and the ongoing development of the core registry can be managed together.

The aim is to have a git project which shares the commit history with the core project, up to a defined point.  The final commits in this project are customisations and packaging set up which are ready to replay whenever the shared history with registry-core is updated.

## Initial Set Up

* Create a new git repository with no commits
* Set up the [UKGovLD registry-core](https://github.com/UKGovLD/registry-core) as a git remote
* Use <git rebase> to adopt the entire history of the ukgovld registry-core master branch
* Implement configuration and packaging changes as commits at the most recent end of the history

## Ongoing Changes

* To alter the project customisation:
** keep adding git commits to the top of the commit tree
* To adopt change from UKGovLD:
** <git fetch> from the UKGovLD remote
** <git rebase> from the UKGovLD remote master branch
* This should replay all the configuration changes on top of the changes brought in from the core project.
** Any merge conflicts are signs that the configuration set up has altered and amendments may be required.