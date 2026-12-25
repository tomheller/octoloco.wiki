# Looking at a pull request

Select a PR to open it beside the list. The top shows why it is in your inbox, its CI state and size, and the actions.

![The overview tab of a pull request](images/detail-overview.png)

Tabs: **Overview**, **Activity**, **Conversation**, **Review threads**, **Checks** and **Files changed**.

**Activity** lists what happened, newest first.

![The activity tab](images/detail-activity.png)

**Conversation** shows review summaries and comments on the PR as a whole, oldest first, also offline. Long reports from bots are folded. **Comment** adds one of your own, at once.

![The conversation tab](images/detail-conversation.png)

What others wrote since you last read it is marked **New**, and the tab says how many there are until you open it. This counts from the first time you looked at the PR.

**Review threads** shows the conversations on the code, with buttons to jump between unresolved ones. Suggested changes show as a small diff. **Reply** and **Resolve** act on GitHub at once. Long comments are shortened; the link opens the full thread on GitHub.

![The review threads tab](images/detail-threads.png)

**Checks** and **Files changed**:

![The checks tab](images/detail-checks.png)
![The files changed tab](images/detail-files.png)

**Review changes** (`r`) opens the [review view](Reviewing-Changes) with the full diffs.

Beside or below the tabs you find the reviewers (on your own PR you can [ask them again](Your-Own-Pull-Requests#ask-for-another-review)), the local worktree and **Open in Claude**, which opens a review in Claude Code desktop with the prompt filled in; you send it yourself. Each PR also has a private note and a checklist that never leave your machine.
