# Reviewing changes

Press `r` on a PR, or click **Review changes**, to read its changes, comment on them and send your review.

![The review view with a comment and a suggested change](images/review.png)

The diffs are read from your local clone, so the repo has to be cloned; if it isn't, the view offers to do that. Opening a PR fetches it, but never touches your branches or working files. Once fetched, it also opens offline.

## Reading

- Files are in a tree on the left, one open at a time. Tick **Viewed** when you are done with one; it is unticked only if that file changes.
- Switch between **Unified** and **Side by side**, hide whitespace changes, or unfold the unchanged lines.
- When you have reviewed the PR before, **Since my review** shows only what is new, even after a force push.

![Side by side](images/review-split.png)

Viewed files are remembered on your machine only.

## Commenting

- **One line:** click its line number.
- **Several lines:** drag over the line numbers, or shift-click.
- **The whole file:** click **Comment on file**.

Comments are marked **Not sent yet** and stay on your machine until you finish the review, also when you close the view. You can only comment on changed lines and those close to them, as GitHub takes no others.

If the PR changes, your comments move along with their lines. If the lines are gone, put the comment on the whole file or delete it before sending.

Threads already on GitHub show at their lines too. **Answer on GitHub** opens them there.

### Suggesting a change

Click **Suggest a change** while commenting on lines of the new version. The lines are put into the comment for you to edit. It uses GitHub's own suggestion format, so the author can apply it on GitHub. Remove all the lines to suggest deleting them.

![Writing a suggested change](images/review-suggest.png)

If those lines change before you send it, the suggestion is held back, so that applying it cannot undo newer work.

## Images

Compare the two versions **side by side**, as an **onion** overlay, with a **swipe**, or by their **pixel diff**.

Click **Mark an area** and draw a box to comment on that part.

![Commenting on a marked area of an image](images/review-image.png)

GitHub has no comments on image areas. Others see a comment on the file that gives the position and size of the area in words, without a picture. Octoloco draws the box again.

## Finishing

**Finish review** sends your comments and an optional summary together as one review.

![Finishing a review](images/review-finish.png)

| Choice | What happens |
|---|---|
| Comment | Sends them without a verdict |
| Approve | Approves the PR |
| Request changes | Asks for changes before it is merged |
| Only mark as reviewed | Sends nothing. Remembers this version on your machine, for **Since my review** |

On your own PR you can only comment. If new commits arrived while you were reading, Octoloco tells you before it sends anything: look at them first, or send the review for the version you read.

This is the only thing Octoloco ever writes to GitHub.
