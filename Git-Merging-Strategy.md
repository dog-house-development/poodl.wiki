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
* Switch to dev `git checkout dev`
* Pull from github `git pull origin dev`  
Now your local dev branch is up to date with githubs

## Branch off of dev
_On branch `dev`_
* Create a new branch and switch to it  
`git checkout -b <branch-name>`  
* Branches should be named in the following way  
`<zenhub-ticket-number>-<2-3 word description of ticket with dashes '-' between each word>`  
_Example:_ `44-walk-dog`

## Commit your changes
* Once you have finished working on your ticket, commit your changes  
_(small tickets where only one commit is necessary)_  
* Stage your changes `git add .`  
* Commit `git commit -m "<ticket number> <short descripiton>`  
_Example:_ `git commit -m "44 Take the dog for a walk around the block"`  

_See [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)_

For larger tickets, commit as you finish sections, and use the same ticket number at the beginning, but describe the commit as the section that you just completed  
`git commit -m "<ticket #> <description of changes>`  
Example:  
* _do some work_  
`git commit -m "44 Take dog to corner"`  
* _do some more work_  
`git commit -m "44 Make dog poop"`  
* _finish the ticket_  
`git commit -m "44 Take dog back home"`

## Push to a new branch
_On the branch that you made your changes_  
Push to a new branch that is named the same as your local branch  

`git push origin <ticket #>-<ticket description>`  
_Example:_ `git push origin 44-walk-dog`  

## Create a pull request 
Once your branch has passed the pipeline, **create a pull request**  

The title of your pull request should reflect the ticket number and the description, very similar to your commit message  
`<ticket #> <Description>`  
_Example:_ `44 Take the dog for a walk`  

If you are still working on the branch and created a pull request so that it can be reviewed, add the prefix `WIP:` to be sure it isn't merged  
_Example:_ `WIP: 44 Take the dog for a walk`

The description of the pull request should include some explanation of what this pull request will do. Also add `Closes #issue-number` to the description so that the issue will be automatically closed.`

## Merge pull request into dev
Once your pull request has been reviewed and approved by 2 other people, you may merge it into the `dev` branch
