All steps of the planning and organization of new features and bug fixes are organized through the [scrum board](https://github.com/orgs/Signify-epfl/projects/2) here on Github.
Tasks are compartmentalized as entries in the [scrum board](https://github.com/orgs/Signify-epfl/projects/2) and distributed into 1 week sprints.

### User stories

Any new task must be associated with a user story.  
A user story must match the following format:  
`As a <role>, I want to <action>, so that <reason>.`  
e.g. `As an active user, I want to log in to the app using my email, so that my data can be saved between sessions.`  
A user story should also list acceptance criteria that detail the requirements to count them as completed.  
New user stories can be added to the scrum board under the status `Product Backlog`.

### Issues

Before starting development on a code related task, it should be converted to an issue. This can be done through the [scrum board](https://github.com/orgs/Signify-epfl/projects/2) by clicking a task.  
Once an assignee fixes the issue, they must create a pull request linked to that issue.  
a separate developer will then need to review and approve the request to merge it with the app's main development branch.
Once changes are approved the changes should usually be merged into the main branch instantly.

### Task Anatomy

Before making any contribution, you **must** mark a task you are assigned to in the [scrum board](https://github.com/orgs/Signify-epfl/projects/2/views/1) with the status `In Development`.  
Once completed, mark it as `In Review`.  
After a separate developer approves your work, the task shall finally be marked as `Done`.

The following fields in a task detail what the objective of your work is:

- title: What does this task aim to do?
- description: What specific changes will be made when this task is completed?
- nature: Is this a user story or a single sprint task?
- priority: How important is this task?
  - P0: Should be done before any other task.
  - P1: Should be done by the end of the current sprint.
  - P2: Can be pushed back if necessary.
- status: What stage of development is this task in?
  - Product Backlog: this is an unfinished epic, an unimplemented user story, or a task planned for a future sprint.
  - Sprint Backlog: this task should be considered for the current sprint.
  - In Development: this task is currently being worked on.
  - In Review: this task is awaiting review from another developer.
  - Done in Sn: this task was reviewed and marked as done in sprint n.
- assignee: Who is or will be working on this task? (set before status `In Development`)
- estimated time: How long do you estimate this task to take to complete?
- actual time: How long did this task take to complete? (set after status `Done`)
- scope: Which part of the project does this task primarily affect?
- epic: Which broad set of features does this task aim to build up?

The title and description of a change should match the conventions for git commit messages.  
Task fields are to be set as soon as possible in a task's life cycle.  
Each of the fields above must be filled in by the time a task is marked as `Done`.  
