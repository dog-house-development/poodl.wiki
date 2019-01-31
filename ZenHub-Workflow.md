Rules and information on using ZenHub for our Scrum process.

> ZenHub is agile project management within GitHub. Add powerful tracking, planning and reporting features to GitHub! -**ZenHub.com**

For ESOF423 we are required to come up with three artifacts
- Product Backlog
- Sprint Backlog
- Burndown Charts

The following information shows how we use [ZenHub](https://www.zenhub.com/) to create those artifacts. In order to see ZenHub, you must install the chrome extension or navigate to [our repo on the ZenHub app](https://app.zenhub.com/workspaces/poodl-5c489dd618676310d6667d99/boards?repos=167115996)

# Boards
We use [our ZenHub boards](https://app.zenhub.com/workspaces/poodl-5c489dd618676310d6667d99/boards?repos=167115996) to organize our issues, epics, and pull requests so we can see what we will work on in the future, what we are working on for this sprint, and what is currently in progress. It also keeps track of what issues are ready to be reviewed, and what issues are completed.

# Milestones
Milestones in GitHub represent each of our sprints. Our sprint length is two weeks. Each sprint is named generically `Sprint 0, Sprint 1` etc. Having each of our milestones as a sprint allows us to generate [our ZenHub burn down charts](https://app.zenhub.com/workspaces/poodl-5c489dd618676310d6667d99/reports?report=burndown&milestoneId=3996792). However, this only is generated for each sprint and not for the span of our project. That is where releases come in!

# Releases
ZenHub allows you to assign issues to releases. We assign every issue in our project to our only release: `Final Release` Having this release allows us to generate [our ZenHub release report](https://app.zenhub.com/workspaces/poodl-5c489dd618676310d6667d99/reports?report=release&release=5c4e2d380c48b719f602ac12). This is a chart showing how much we have completed of our full Scrum project. In Scrum we also need to define our product backlog items which we represent as ZenHub epics.

# Epics
Epics in Zenhub are essentially issues with other issues attached to them. We represent our product backlog items as Epics. We define these items as a general goal that takes multiple issues to complete. Our epics consists of our organized version of [the customer's product backlog](https://docs.google.com/spreadsheets/d/1Niju8daB_hehsAQgJ0GApVScs6eULxWTnXa1f4avv7U/edit?usp=sharing). When you initially create an epic, you must assign it to the `Final Release`. If you are not going to immediately create issues that are part of the epic you must give the epic a story point estimate. This keeps our total expected story points for the release at about where it would be if we created individual issues. If this epic is part of the current sprint, assign the correct milestone and move it to the **Epics in Progress** board. 

> The **Epics in Progress** board shows us what epics we plan to have done by the end of the current sprint. They are ordered by priority.

If this epic's sprint has not been decided move it to the **Product Backlog/Epics** board.

> The **Product Backlog/Epics** boards keeps track of epics that we plan to complete in future sprints, they don't have to have issues assigned to them. The board is also ordered by priority of completion.

