## Commits Policy

The commits and their messages will adopt the following standards:

* A commit must be made for each functional component of the feature described in the branch name;
* The commit title must begin with a verb in the imperative, indicating it’s scope;
* The commit title must begin with upper case;
* The commit title must have length of 50 characters or less.

## Issues Policy 

The issues created at repository will be mapped according the features defined by development team. Each issue represents a feature, but can also be created to bugs and refactorings to be made in the project. The issues must have a label indicating which type is it - **feature**, **bug** or **refactoring** - and must be the assign option to define those responsible for it. The issue closing is made by configuration managers after integrate the feature or correction into development branch.

## Branches Policy 

The project will have 3 branch levels: **master - devel - issues**. The **master** branch will receive a pull request for each delivery in the Introduction to Games Development course (deliveries of **30%**, **70%** and **100%** of the game). The **devel** branch will receive pull requests of implemented features or bugs fixed. The **issue** branches will be created from the most up-to-date version of devel and a branch will be created to resolve each issue. Once the issue is resolved, it’s integration into the devel will be done through an rebase followed by a pull request for the devel.

## Code Approval Policy

The approval and integration of the code will be done at each pull request from the development team for the devel branch. The pull requests will be analyzed by the software configuration management team and will be done if such conditions are met:

* No conflict with current devel;
* The continuous integration tool indicate compilation without warning;
* The feature is complete or the bug fixed;
* No new apparent bug was introduced.
