# Project Process Operation

- During the planning phase, the project owner must first complete the target planning for the project in charge and create corresponding issue tasks, and set a milestone for the target tasks to be opened and specify assignees. For tasks that have not been confirmed for milestone and planning, the project owner can uniformly set such tasks to the backlog project. You need to create and follow up issues in the project, communicate and coordinate with relevant assignee, and estimate and follow up issues such as project/issue risks.

- During the development phase, assiginees start to execute the assigned issue Task. assiginees need to synchronize and update the status and progress of the issue task in a timely manner. After the issue development task is completed, you must issue assiginee to submit pr and specify the corresponding reviewer.

- During the code merging phase, assiginees need to be modified according to the comments of reviewers. After all reviewers approve, put testing-before-checkin on the pr to start the CI test. reviewers can enter the pr only after they pass the test. When Reviewers merge code, it is forbidden to use Create a merge commit. You should select Squash and merge or Rebase and merge. If pr contains multiple commits, you must select Rebase and merge.

-During the release phase, the project owner must ensure that all gating tasks have been completed and all functional tests have passed. The Release owner is responsible for releasing the project, updating it to repo, and then releasing it on Github.
