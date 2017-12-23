# Proposed Git Workflow

This is a proposed Git workflow to be used when developing the project. Feel free to discuss changes in the respective thread in our Google Groups page.

## A Note On GitFlow

GitFlow is a popular branching model used by many teams but it has some problems outlined by the articles linked at the bottom of this page. It has its uses but does not fit all projects. One of its major drawbacks is that it creates a non-linear commit history and requires too many branches and merges that can make finding a bug in a particular commit difficult. A messy, non-linear commit history works fine, however, there are cleaner and arguably better ways to use Git.

## The Proposed Alternative

This repository will maintain a semi-linear commit history. A purely linear commit history is generally unhelpful and will not be discussed here. Note that while articles like the ones referenced below talk of "linear commit histories", the models they suggest are actually semi-linear.

### Master Branch
The master branch should reflect the latest state of the project's development and does not always reflect a production-ready state of the project. Commits should *never* be directly pushed to master.

### Feature Branches
Feature branches are how the master branch evolves. Every single commit made to master is merged from a feature branch. The feature branch lifecycle is as follows:

- A feature branch is created by branching off of master and is named according to the feature being added
- Commits are added to the feature branch
- Once a feature is completed, the developer rebases their local branch to include the latest commits from origin/master, then merges their changes into master. 

### Release Branches
Once the master branch has reached a desired version, a release branch is created as a permanent representation of that version of master. If a bug is found on the release version, it is *not* to be fixed on the release branch. Rather, the fix must be implemented in the master branch and then cherry-picked onto the release branch.

The exception to this rule is that there may be a case where implementing the fix on the master branch would introduce unwanted features to the release branch that were to be released as a later version. Then, the fix could be implemented on the release branch itself. If this is done, the release branch *should not* be merged back into master, but the change should be noted to be included in the next release of master. However, this exception should never apply to this project because of the proposition of feature toggles that is discussed below.

### Using commitizen and Conventional Commit Messages
All commits will adhere to the default convention used by [commitizen](https://github.com/commitizen/cz-cli), which is based on the conventional commits specification found [here](https://conventionalcommits.org/). The purpose of using commitizen is that it forces consistency of commits making them much for useful and descriptive. Having conventional commits allows for the use of automatic changelog generation with packages like standard-version, discussed below. This would make it easy for developers and users to know which versions include which features and fixes.

### Using standard-version
The utility standard-version automatically bumps version numbers according to semantic versioning based on conventional commit messages. The commit message conventions determine the severity of the code change which then determines how to increment the version number. It also generates a changelog based on commit messages.

### Continuous Integration
This model is designed to work well with continuous integration (CI) platforms. This repository uses [TravisCI](https://travis-ci.org/). The master branch is the branch that will be continuously integrated. Every merge into master from a feature branch will trigger TravisCI to run tests on the master branch. Since the master branch is continuously integrated and all release branches come from master, there are times where the master branch is production-ready. This model encourages developers to test all of the code they write for this project.

To help monitor how much of the code is being tested, the test results are sent to [Coveralls](https://coveralls.io/) which gives a badge of the percentage of code being covered by tests.

### Semantic Versioning
The project and tools it uses use semantic versioning. Details of how semantic versioning works can be found [here](https://semver.org/).

### Feature Toggles
To discourage commits from being created in release branches that are not cherry-picked from master, developers should practice the use of feature toggles. The name provides much of its own definition. The project should be configured in such a way that every single feature can be turned on or off. This is necessary so that when a bug is found with a feature in a released branch and master has had unreleased commits to it after that release branch was created, a new release branch can still be created from master and those new or unfinished features can be turned off. The release can be versioned as a patch even though it may contain some new hidden features. Then, when the features are completed, a new release branch is created with those features turned on. 

This can also be useful for if a certain feature causes a major issue. Until a proper fix can be created in master, a commit that just toggles that feature off can be cherry-picked onto that release branch. This approach still guarantees a semi-linear commit history and makes the project more flexible. Plus, toggling features keeps the project separated into smaller, easily-testable parts.

## Usage Scenarios
In order to properly demonstrate the workflow, here is an example scenario that shows the process of how a developer contributes to this project while following the workflow guidelines.

Developer A:
- forks the repository
- creates a feature branch from the master in his/her fork
- adds commits for the feature
- rebases his/her branch to include the latest commits of origin/master
- creates a pull request on the original repository that points to the feature branch in his/her fork

Developer B:
- has push access to the original repository
- needs to work on a feature that cannot be done in a fork (one that relates to the project specifically like setting up continuous integration)
- creates a feature branch locally with his/her changes
- pushes the feature branch to origin
- rebases his/her branch to include the latest commits of origin/master
- creates a pull request to have that feature branch merged into master

Developer C:
- is responsible for merging pull requests
- verifies that the pull requests have been rebased to include the latest commits from master
- performs a code review of the pull request
- merges the branch into master or denies the pull request

Developer D:
- notices that the included features complete a sprint or iteration on the project backlog
- chooses a commit on which to base the release branch
- creates a release branch whose name matches the defined specification
- clones the release branch and verifies all of the tests pass locally
- builds the release branch and pushes it to production

Developer E:
- discovers an issue with the latest release
- commits a fix for the bug to the master branch of his/her existing fork
- rebases his/her branch to include the latest commits of origin/master
- creates a pull request to have his/her fix added to origin/master

Developer F:
- verifies the fix made by Developer E
- merges the fix into origin/master by accepting the pull request
- creates a new release branch based on the commit made by Developer E
- builds the release branch and pushes it to production

## Q/A
> Is it safe to treat the master branch as the staging branch?

Yes. As long as the continuous integration tests pass on the commits to master, the master branch should most of the time reflect a production-ready state. As long as developers write good tests, there is little reason for a *development* branch.

> GitHub seems to encourage the use of non-linear commit histories. What is so great about linear or semi-linear commit histories?

When contemplating a merge of a pull request, GitHub does not check if a branch needs to be rebased unless it is a "protected" branch. Even if it is a protected branch, the option to update the branch does not rebase the commits. Rather, it merges the master branch into the feature branch. Doing so creates a non-linear commit history. A non-linear commit history is poor practice because, as the project scales, it is harder to interpret the commit history. Imagine a release branch is created in a repository using a non-linear workflow like GitFlow and there was a critical bug found in production. Unless the project was very well-documented, it would be hard to find or even remember where and when the feature that introduced the bug was added to the project. One could waste a lot of time and money finding the bug. It is easier to find a commit with a linear or semi-linear history than a non-linear one because there are not as many nodes in the commit graph. Using GitFlow is still a viable option because there is no optimal approach when it comes to Git. It would not be hard, for example, to search through a non-linear commit history if the developers used some sort of convention with their commits. The semi-linear approach is not an objective truth. Deciding to use or not use a non-linear approach is a matter of preference and depends on the project. For a forking and pull request based open source project, a semi-linear approach seems to be the most efficient and makes the most sense.

> Why rebase before submitting a pull request?

Suppose a developer is working on a feature at the same time another developer is working on another feature. The first developer has a feature branch that addresses some bugs found in the code upon which the second developer's feature is based. The first developer merges the changes into the master branch. Now, the second developer is working on an old version of master. This could cause some merge conflicts when creating a pull request. Someone would have to merge the changes, fix the conflicts, and then commit the fixes. However, if the second developer would have rebased his/her branch so that it is based on the latest version of origin/master, he/she could find any conflicts locally and fix them before ever creating a pull request. Keep in mind that the master branch is continuously integrated. It is best practice to make sure the tests are always passing on the master branch. Rebasing and fixing problems locally can prevent a CI test from failing on master. The idea is to keep master as clean as possible so that a release can easily be branched off when necessary.

## Closing Thoughts
Please provide feedback and review this model on Google Groups. It is not finished but provides some foundation to the kind of workflow that may be best for this type of project. A list of the rules will be located in CONTRIBUTING.md once the developers come to an agreement on what workflow to use.

## Reference

This is an original workflow created by [@cavatron](https://github.com/cavatron) that was inspired and based upon the following articles:

[Stable Mainline Model](http://www.bitsnbites.eu/a-stable-mainline-branching-model-for-git/) by Marcus Geelnard

[Cactus Model](https://barro.github.io/2016/02/a-succesful-git-branching-model-considered-harmful/) by Jussi Judin