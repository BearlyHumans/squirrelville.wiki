## Version control

[Git](https://git-scm.com/) is the version control tool system we are using to work collaboratively and organise our project files. Our project is being hosted in a repository on [GitHub](https://github.com/) (what you're on right now!). We have found GitHub to integrate much more effortlessly into our workflow than other alternatives like BitBucket.

## Implementing and reviewing features

Each new feature, change, or bug fix is implemented on a new branch. At least one review is required before it can be merged into the main branch.

Reviewers should refer to the requirements of the tasks the branch is addressing in order to determine whether it's in a good state to be merged.

## Team communication

Communication among the team is conducted through [Discord](https://discord.com/), a free group chatting platform. Discord was chosen because, as a group primarily consisting of gamers, we have the most experience using Discord over alternatives like Slack. Furthermore, unlike Slack, Discord has voice and video sharing capabilities which make it much easier to collaborate online.

## Task organisation

[Trello](https://trello.com/) is a Kanban board used to manage the tasks that make up our project.

Tasks begin in the "Backlog" column and make their way through each of the columns as the task is worked on. All of the columns are:

* **Backlog:** Tasks that need to be completed but not urgently.
* **Priority:** Tasks that need to be worked on very soon.
* **Doing:** Currently working on the task.
* **Ongoing:** Tasks that are constantly being worked on over the duration of the project.
* **Check/Review:** Tasks that are awaiting someone to check it.
* **Completed:** Completed tasks.

Each task has a list of requirements that need to be addressed in order for the task to be considered complete. Once complete, the task is moved to the "Check/Review" column where waits to be checked/reviewed by a fellow team member. It is then finally moved to the "Completed" column.

# Process review (13/05/21)

### Version control

Issues:
1. Commits are too infrequent and contain too many changes.
2. Commit messages lack in detail or contain too much detail.
3. There are too many unused branches sitting on the repository.

Solutions:
1. Figure out what your next commit should achieve before starting to code. Then, once achieved, commit. Treat each commit as a little checkpoint on your way to completing the overall goal of the branch/pull request.
2. A commit message should describe the goal of the commit on a surface level. If someone wants to know more, they can dive into the commit and view the code. Usually, the message should start with a verb (i.e. "fixed", "improved", "removed") and be one sentence.
3. Continue deleting branches once they have been merged into main branch. Any other branches are the responsibility of the person who created it. Fortnightly, included in our regular team meeting, we should prune any abandoned and forgotten branches.

### Wiki

Issues:
1. Revision history contains edits with the same default edit message.

Solutions:
1. Add custom messages when editing pages. If you are finding that it's hard to describe everything you've edited in a concise message, consider splitting the edit into multiple edits. Each edit should be for a distinct reason so the revision history is clearer, similar to committing code to a branch.

### Time tracking

Issues:
1. Entries aren't descriptive enough for what they are tracking.

Solutions:
1. Add more descriptive entry messages (without them becoming too long).
