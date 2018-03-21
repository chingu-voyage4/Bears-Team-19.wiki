_Adapted from the Chingu Voyage wiki_

# Working / Development / Master Branch Workflow

We are using the workflow model described in the Voyage wiki. This model is based on the assumption that your team will set up a skeleton repo in GitHub from which all team members will then clone to their computers.

## Git Branches

A three level hierarchy of branches is created through which changes are promoted.

### Working Branches
They are individual branches created by each developer when they are working on changes and bug fixes. 

The convention we will use to name branches is the following:
_type_/#_number_-_description_
for example `feature/#12-login`

_type_ represents the type of branch and should be one of the four following options: `bug`, `feature`, `refactor` and `style`.

_number_ is the number identifying the issue. The issue numbers are displayed with a # in GitHub (e.g. #12) but not in Waffle. **Update**: Include the # in the branch name, Waffle doesn't seem to like it when it's not there.

_description_ should be a short description as a reminder of the purpose of the branch.

See [Working with Waffle](https://github.com/chingu-voyage4/Bears-Team-19/wiki/Working-with-Waffle.io#naming-branches) for more information on naming branches.

### `development` Branch
Reflects the candidate code for the next release. 
Developers work in working branches, which are then pulled into this branch. All code
pulled into this branch must be tested and undergo peer review as part of the PR process.

### `master` Branch
Only updated from PR's from the development branch for release. This
branch always reflects the current production release.

## The Workflow

![Git Workflow](https://github.com/Chingu-cohorts/voyage-wiki/blob/development/images/Git%20Workflow.png)

1. Once the skeletal repo is built in GitHub team members will clone it to their individual computers. Working branches are created for specific features and tasks (like bug fixes) you will be called upon to perform.
2. All normal development activities occur on team members individual computers. Commits should be frequent and each commit should have a discrete, atomic purpose.
3. Changes should be frequently push to the working branch on GitHub that matches the one on individual computers. This ensures that if a computer is lost, stolen, or malfunctions your work will still be available to the rest of your team.
4. From time-to-time you may need to pull working branches to your individual computer. For example, when you are helping another team member with one of their tasks.
5. Once a feature has been unit tested a Pull Request (PR) should be created to fold it into the development branch. It's always a good idea to require that PR's be reviewed by another member of the team. This helps to ensure that the quality of the app is maintained.
6. When a group of features are ready to be promoted to Production they should be thoroughly tested together an then a Pull Request created to move them into the master branch which reflects the code base that's in Production or soon to be promoted to Production. 
7. Once the PR to the master branch has been completed you are then ready to release its contents into your Production runtime environment.

## References
[Chingu Wiki](https://github.com/Chingu-cohorts/voyage-wiki/wiki/ProjSetup-Git-Workflow)