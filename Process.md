## Version control

[Git](https://git-scm.com/) is the version control tool system we are using to work collaboratively and organise our project files. Our project is being hosted in a repository on [GitHub](https://github.com/) (what you're on right now!). We have found GitHub to integrate much more effortlessly into our workflow than other alternatives like BitBucket.

## Implementing and reviewing features

Each new feature, change, or bug fix is implemented on a new branch. At least one review is required before it can be merged into the main branch.

Reviewers should refer to the requirements of the tasks the branch is addressing in order to determine whether it's in a good state to be merged.

## Team communication

Communication among the team is conducted through [Discord](https://discord.com/), a free group chatting platform. Discord was chosen because, as a group primarily consisting of gamers, we have the most experience using Discord over alternatives like Slack. Furthermore, unlike Slack, Discord has voice and video sharing capabilities which make it much easier to collaborate online.

The Discord server is split up into several categories containing many channels dedicated to specific aspects of our project. As of 13/05/21, our server is split up into 7 categories:

* **Important:** Contains important links and information.
* **General:** Contains general information and discussions not specific to the project.
* **Pitch:** Contains discussions and information regarding pitches to supervisors and sound design students.
* **Design:** Contains discussions about the design of the game and the game design document (this wiki).
* **Development:** Contains discussions about the implementation of the game and any SWE40001-specific channels.
* **Audio:** Contains discussions about SFX and music within the game.
* **Voice Channels:** An area where we conduct weekly team meetings and collaborate.

<details>
  <summary>Screenshot</summary>

  ![image](https://user-images.githubusercontent.com/62001991/118097666-539cd780-b416-11eb-93f9-14a757cc6d68.png)  
</details>

## Task organisation

[Trello](https://trello.com/) is a Kanban board used to manage the tasks that make up our project.

Tasks begin in the "Backlog" column and make their way through each of the columns as the task is worked on. All of the columns are:

* **Backlog:** Tasks that need to be completed but not urgently.
* **Priority:** Tasks that need to be worked on very soon.
* **Doing:** Currently working on the task.
* **Ongoing:** Tasks that are constantly being worked on over the duration of the project.
* **Check/Review:** Tasks that are awaiting someone to check it.
* **Completed:** Completed tasks.

A snippet showing the layout of our Trello board is shown below.

![image](https://user-images.githubusercontent.com/62001991/118096795-2d2a6c80-b415-11eb-9ec1-cc114bd13243.png)

Each task has a list of requirements that need to be addressed in order for the task to be considered complete. Once complete, the task is moved to the "Check/Review" column where waits to be checked/reviewed by a fellow team member. It is then finally moved to the "Completed" column. The person who reviewed the task should state that in the description of the task (e.g. "Reviewed by Jordan").

Each task is given a label to categorise them based on what the task involves. As of 13/05/21, the labels being used are as shown below.

![image](https://user-images.githubusercontent.com/62001991/118096587-e63c7700-b414-11eb-9ab8-9b106c57612c.png)

## From task to pull request

### Preparation
1. Establish requirements for the task.
2. Clarify design requirements with game designers and programming requirements with programmers.

### Setup
3. Ensure your local repository is up to date (pull from origin).
4. Create a branch from main for the task. Name it concisely and appropriately (lowercase with dashes separating words).

### Development
5. Commit frequently. Name each commit appropriately and concisely.
6. Push your commits occasionally (after each work session and when you're ready to make a pull request).

### Pull request
7. Create a new pull request on GitHub from the [pull requests](https://github.com/BearlyHumans/squirrelville/pulls) tab.
8. Use an appropriate title that perfectly describes the pull request in a short statement.
9. Describe what the pull request adds/removes/fixes/improves/etc. Include any information that would bring a fellow teammate up to speed with what the pull request achieves.
10. If possible, include screenshots, GIFs, or videos to demonstrate what the pull request achieves.
11. Include a link to the Trello card this pull request is for and link to anything else of relevance (e.g. [GitHub issues](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue)).
12. If necessary, provide reproduction steps to make it easy for others to replicate what the pull request resolves.
13. If the pull request is not ready to be merged for any reason, assign the "incomplete" tag to the pull request.
14. Publish the pull request. You're done!

## Merging a pull request

Note: You are unable to merge your own pull requests.

### Testing
1. Checkout the branch of the pull request in your Git client of choice.
2. Test the pull request by following any reproduction steps outlined.
3. Attempt to ensure that no other features were broken by this pull request ([regression testing](https://en.wikipedia.org/wiki/Regression_testing)).

### Reviewing
4. If the pull request has faults or doesn't address most, if not all, of the requirements in the Trello card, leave a review requesting changes with an explanation of what needs to be addressed.
5. If the pull request is good and addresses all requirements, leave an approving review (with a kind message <3).

Feature pull requests must have an approving review from a designer and a programmer for them to be merged.

### Merging

5. When creating the merge commit, the default commit message is sufficient.
6. Delete the branch after merging to keep the repository clean.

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

### Task management

Issues:
1. It is unclear who is reviewing tasks in the "Check/Review" column.

Solutions:
1. State that you reviewed the task in the task description before moving it to the "Complete" column (e.g. "Reviewed by Jordan").

# Process review (20/05/21)

### Time tracking

Issues:
1. Meetings are unorganised and switch topic often.
2. It is hard to identify where time is spent because individual time logs contain multiple labels.

Solutions:
1. More structured meetings (put together a meeting agenda prior to the meeting)
2. Stop Toggl when we move onto a different topic/task and ensure each individual time log has only one label assigned to it.

# Process review (12/08/21)

Issues:
1. We are not providing task time estimates.
2. We are not managing the risk associated with tasks. Furthermore, blocking points were difficult to identify with evidence.
3. We lack a process for testing.
4. The programmers are not checking with the designers before merging new features.

Solutions:
1. Time estimates are to be added when a task is moved into the 'Doing' column on Trello. The actual time a task took to complete must be added to the task when the task is completed. Jake was assigned to collate and manages time estimates.
2. A Trello power-up was added to allow us to track dependencies. Each teammate is responsible for identifying and adding the dependencies of the tasks they manage. Lachlan was assigned to manage risk.
3. Jordan was assigned to implement and enforce a proper testing process.
4. An approving review must be made by a designer on each feature pull request (on top of one from a programmer) before they can be merged.