Rules and information on using ZenHub for our Scrum process.

> ZenHub is agile project management within GitHub. Add powerful tracking, planning and reporting features to GitHub! -**ZenHub.com**

For ESOF423 we are required to come up with three artifacts
- Product Backlog
- Sprint Backlog
- Burndown Charts

The following information shows how we use [ZenHub](https://www.zenhub.com/) to create those artifacts. In order to see ZenHub, you must install the chrome extension or navigate to [our repo on the ZenHub app](https://app.zenhub.com/workspaces/poodl-5c489dd618676310d6667d99/boards?repos=167115996)

- [Boards](#boards)
- [Milestones](#milestones)
- [Releases](#releases)
  - [ZenHub Releases](#zenhub-releases)
  - [GitHub Releases](#github-releases)
- [Epics](#epics)
- [Issues](#issues)
- [Pull Requests](#pull-requests)

# Boards
We use [our ZenHub boards](https://app.zenhub.com/workspaces/poodl-5c489dd618676310d6667d99/boards?repos=167115996) to organize our issues, epics, and pull requests so we can see what we will work on in the future, what we are working on for this sprint, and what is currently in progress. It also keeps track of what issues are ready to be reviewed, and what issues are completed.

# Milestones
Milestones in GitHub represent each of our sprints. Our sprint length is two weeks. Each sprint is named generically `Sprint 0, Sprint 1` etc. Having each of our milestones as a sprint allows us to generate [our ZenHub burn down charts](https://app.zenhub.com/workspaces/poodl-5c489dd618676310d6667d99/reports?report=burndown&milestoneId=3996792). However, this only is generated for each sprint and not for the span of our project. That is where releases come in!

# Releases
## ZenHub Releases
ZenHub allows you to assign issues to releases. We assign every issue in our project to our only release: `Final Release` Having this release allows us to generate [our ZenHub release report](https://app.zenhub.com/workspaces/poodl-5c489dd618676310d6667d99/reports?report=release&release=5c4e2d380c48b719f602ac12). This is a chart showing how much we have completed of our full Scrum project. In Scrum we also need to define our product backlog items which we represent as ZenHub epics.

## GitHub Releases
GitHub releases also known as tags are a way to mark specific points in the commit history. Every time we create a pull request to merge dev into master we will make a release marking that point in history. 

We use semantic versioning, follow the [instructions for producing a version number](https://semver.org/). Each release tag starts with `v` like so: `v<MAJOR>.<MINOR>.<PATCH>`.

See our [current releases](https://github.com/dog-house-development/poodl/releases).

When making the release make a descriptive title explaining what this release is. In the description it should be clear why the release was necessary.

# Epics
Epics in Zenhub are essentially issues with other issues attached to them. We represent our product backlog items as Epics. We define these items as a general goal that takes multiple issues to complete. Our epics consists of our organized version of [the customer's product backlog](https://docs.google.com/spreadsheets/d/1Niju8daB_hehsAQgJ0GApVScs6eULxWTnXa1f4avv7U/edit?usp=sharing). When you initially create an epic, you must assign it to the `Final Release`. If you are not going to immediately create issues that are part of the epic you must give the epic a story point estimate.

> Our story point estimates represent how many hours it would take to complete the issue.

 This keeps our total expected story points for the release at about where it would be if we created individual issues. If this epic is part of the current sprint, assign the correct milestone and move it to the **Epics in Progress** board. 

> The **Epics in Progress** board shows us what epics we plan to have done by the end of the current sprint. They are ordered by priority.

If this epic's sprint has not been decided move it to the **Product Backlog/Epics** board.

> The **Product Backlog/Epics** boards keeps track of epics that we plan to complete in future sprints, they don't have to have issues assigned to them. The board is also ordered by priority of completion.

# Issues
Each issue on Zenhub is a task to be completed. When we create issues we first assign them to the **Final Release**. And if they are part of the current sprint we assign the correct milestone. Put an initial estimate of how many story points it would take to complete. This does not need to be super accurate as we can change it later on. There is no naming convention for issues but please be descriptive in the title and add a small description explaining what the issue entails. Issues that are created during our sprint meeting should be assigned to an epic. But, smaller issues created later on do not need to be. If an issue was planned on being completed for a certain sprint but it was not, keep the same issue and the same point estimate (unless the total point estimate actually changed). We cannot decrease the point estimate of an issue to show how much we completed because the ZenHub release report does not see past point estimates. Issues that are not planned for the current sprint can stay in the **Future Sprint Tasks** board.

> The **Future Sprint Tasks** board is the default board for any new issues. This is where we keep issues that are not planned for the current sprint. 

If the issue is to be completed in the current sprint, move it to the **Current Sprint Tasks** board.

> The board **Current Sprint Tasks** shows us what tasks we plan on completing in this sprint. They should be assigned to a developer but they are not currently being worked on.

When someone starts to work on an issue they will move it to the **Tasks In Progress** board.

> **Tasks In Progress** is where we put any issue that someone is currently working on. This way we know who is doing what and if we are managing our time well.

Once you are finished working on an issue you will create a pull request to merge your changes into the `dev` branch.

# Pull Requests
When you open a pull request (PR) you should:
1. Assign yourself to the PR. This way we can easily see who opened the pull request on ZenHub.
1. Add the other team members as reviewers. This will send them a notification on slack asking them to review your work.
1. Assign the PR to the current milestone.
1. Add the **Final Release** to the PR.

The `dev` and `master` branches are protected on GitHub meaning they have [rules attached to them](https://github.com/dog-house-development/poodl/settings/branches). In order to merge a branch into `dev` you must have at least 1 approving review. When we are ready to deploy a new release to `master` someone will create a merge request called `Merge dev into master`. This pull request must have at least 2 approving reviews.

