# Repos and worktrees

## Code root

Clones live at `<code root>/<org>/<repo>` (default `~/code`, see [Settings](Settings)). Existing clones are recognised by their git remote.

## Repos

Lists every repo of your enabled orgs, cloned or not.

![The repos view](images/repos.png)

- **Clone** / **Clone all** clone over SSH. If that fails, the reason is shown and you can retry, also over HTTPS.
- **Rescan folders** matches what is on disk. **Refresh from GitHub** reads the repo list again.
- Type to filter, show all, cloned, not cloned or contributed to, and sort by name, last push or open PRs. Orgs fold.
- If an org's repos could not be read (often single sign-on), the reason is shown with **Try again**.

## Branch map

**Branch map** on a repo shows your open PRs and the branches in your clone along the default branch.

![The branch map of a repo](images/branch-map.png)

- What builds on what, and how far each is ahead and behind.
- What needs you, has a conflict or fails, and where it is checked out.
- Show all, only what needs you, yours, or what is on this machine.

`j` / `k` move, `Enter` opens the PR, `r` its review. It fetches in the background and never changes a branch. Branches already in the default branch are counted, not listed. Without a clone you see only the PRs.

## Open a PR in a worktree

Press `w` on a PR. Octoloco fetches it and creates a separate folder next to your clone, in `<repo>.worktrees/pr-<number>`. Your main working tree is never touched.

![Confirming a new worktree](images/open-worktree.png)

Then it opens your editor, a terminal, or Claude.

## Worktrees

![The worktrees view](images/worktrees.png)

Filter by text, show only those you contributed to, made yourself or whose PR is merged or closed, and sort by repo, date added or branch. **Rescan folders** looks for worktrees again.

Worktrees you made yourself are listed too, marked **Made by you**; Octoloco never offers to remove them. Removing one of its own asks first and checks that it has no uncommitted changes. **Clean up…** covers worktrees of merged or closed PRs.
