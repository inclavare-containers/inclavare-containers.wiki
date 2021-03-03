## Milestone Management

You can add a new milestone through the milestone-new milestone path. In the created milestone Directory, you can see the number and status (open/closed) of all issues and pr associated with the milestone and the completion rate of the current milestone. After a milestone is completed, you need to manually set the open milestone to the closed state (milestone does not close with the close of all issues and pr in the directory, and you need to manually set it). Milestones are usually created by the project owner or PM, without the need for general contributors.

## Project Management

You can add a new project through the project-new project path. In the project directory, you can see all the set feature. The project does not need to be associated with milestone, A project can span multiple milestones and at least one milestone. A project is usually created by the project owner or project owner, without the need for general contributors.

## Issue Management

You can use the issue-new issue path to add a new project and complete the description of the issue. For more information about the issue, see the description of the issue. When creating an issue, the project owner must specify an assignee for the issue that has been described, associate the issue with the corresponding project and milestone through the association, and add a label to the issue; for issues that are planned within the Planning Week, the project owner must change the label of such issues from enhancement to epic; For issues that are not confirmed by the project and milestone, you can create issues in a backlog project. Issues are usually created by the project owner or assignee.

## PR Management

Contributors can initiate Code review through pull request (pr). When creating a pr, the contributor can specify reviewer, set corresponding labels, and associate the pr with the corresponding project and milestone. The above management actions are not necessary for contributors.

For reviewer or project owner, the pr management action must be performed before reviewing the pr: adjust or set the corresponding labels, and associate the pr with the corresponding project and milestone.

Note: The project has three states: to do, in progress, and done. The reviewer or the project owner needs to manually configure the task based on the tasks assigned to them. The system does not automatically recognize the status of the issue/pr. After the pr is merged, you need to manually set the pr project to the done status for project maintenance and status update.



