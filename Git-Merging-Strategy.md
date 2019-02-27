### Index
* [Pull from dev](https://github.com/pgiffy/poodl/wiki/Git-Merging-Strategy#pull-from-dev-branch)
* [Branch off dev](https://github.com/pgiffy/poodl/wiki/Git-Merging-Strategy#branch-off-of-dev)
* [Commit changes](https://github.com/pgiffy/poodl/wiki/Git-Merging-Strategy#commit-your-changes)
* [Push to GitHub](https://github.com/pgiffy/poodl/wiki/Git-Merging-Strategy#push-to-a-new-branch)
* [Create a pull request](https://github.com/pgiffy/poodl/wiki/Git-Merging-Strategy#create-a-pull-request)
* [Merge pull request](https://github.com/pgiffy/poodl/wiki/Git-Merging-Strategy#merge-pull-request-into-dev)

![Git merging strategy](https://i.imgur.com/s3RYYaB.png)

## Pull from dev branch

_Assuming you have poodl cloned on your computer with the dev branch and the master branch_

* Switch to dev 
```bash
git checkout dev
```
* Pull from GitHub
```bash
git pull origin dev
```
Now your local dev branch is up to date with GitHub's

## Branch off of dev
_On branch `dev`_
* Create a new branch and switch to it
```bash
git checkout -b <branch-name>
```

* Branches should be named in the following way  
`<2-3 word description of ticket with dashes '-' between each word>`  
_Example:_ `walk-dog`

## Commit your changes
* Once you have finished working on your ticket, commit your changes

_(small tickets where only one commit is necessary, larger tickets should use multiple, but not an excessive amount. If you have over 10 commits on a single pull request then you are doing it wrong.)_

* Stage your changes `git add .`  
* Commit - _note that we like to capitalize the first letter of commit messages_
```bash
git commit -m "<Short but **descriptive** descripiton>"
```

Good commit messages:
> Add senior center id to the three user types

> Refactor dashboard component props to derive from state

> Add new dropdown component and its unit tests

Bad commit messages:
> fdgfdsgfdsg

> Got rid of line

> CLEANED UP CODE
 
_Example:_ 
```bash
git commit -m "Take the dog for a walk around the block"
```

_Please follow the guidelines: [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)_

For larger tickets, commit as you finish sections, and use the same ticket number at the beginning, but describe the commit as the section that you just completed

```bash
git commit -m "<description of changes>"
```

Example:  
* _do some work_  
`git commit -m "Take dog to corner"`  
* _do some more work_  
`git commit -m "Make dog poop"`  
* _finish the ticket_  
`git commit -m "Take dog back home"`

## Push to a new branch
_On the branch that you made your changes_  
Push to a new remote branch that is named the same as your local branch  

```bash
git push origin <local branch name>
```

_Example:_ 
```bash
git push origin walk-dog
```  

Make sure that it passes CI on [Travis](https://travis-ci.org/dog-house-development/poodl) before proceeding

## Create a pull request 
Once your branch has passed the pipeline, **create a pull request**  

The title of your pull request can be default name that github gives you, or you can make it a little more descriptive.

_Example:_ `Take the Dog for a Walk`

If you are still working on the branch and created a pull request so that it can be reviewed, add the prefix `WIP:` to be sure it isn't merged. 
 
_Example:_ `WIP: Take the dog for a walk`

The description of the pull request should include some explanation of what this pull request will do. Also add `Closes #issue-number` to the description so that the issue will be automatically closed.

_See: [Closing issues using keywords](https://help.github.com/articles/closing-issues-using-keywords/)_

Then, link the pull request to the issue that you are closing with ZenHub.

_See [Linking Pull Requests to Issues](https://www.zenhub.com/blog/github-issue-pull-request-linking/)_

## Merge pull request into dev
Once your pull request has been reviewed and approved by 2 other people, you may merge it into the `dev` branch.
