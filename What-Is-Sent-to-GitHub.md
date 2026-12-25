# What is sent to GitHub

Octoloco reads GitHub in the background. It writes only these things, each when you click the button for it:

| What | Where |
|---|---|
| A review, with its comments and answers | **Finish review** in the [review view](Reviewing-Changes#finishing) |
| An answer to a review thread | Review view, or the **Review threads** tab |
| Resolving or reopening a thread | The same places |
| A comment on the pull request | **Conversation** tab, or the description page of the review view |
| Asking a reviewer to look again | **Reviewers**, on [your own PRs](Your-Own-Pull-Requests#ask-for-another-review) |

They are sent as the account the PR belongs to. If the connection breaks while sending, Octoloco looks whether it arrived and never sends anything twice. What could not be sent keeps its words.

Everything else stays on your machine: done, snoozed and pinned PRs, private notes, checklists, viewed files, saved replies, ticked feedback and what you have read.

An [AI assistant](AI-Assistants) you connect cannot send anything to GitHub through Octoloco. What it reads goes to whoever runs it.

Octoloco never merges, pushes or commits.
