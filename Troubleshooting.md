# Troubleshooting

**Windows or macOS will not open the app.** See the first start under [Install](Getting-Started#install).

**Nothing shows up.** Check that at least one org is on (**Choose orgs…**) and that a sync has finished (the pill at the top right). Empty pages say what is missing.

**Not signed in / errors from GitHub.** Run `gh auth status`. **Settings → GitHub status** shows the account, scopes and rate limit.

**An org fails with single sign-on.** Authorize `gh` for that org; the banner links to the page.

**Clone fails.** SSH is used first. Set up your SSH key for GitHub, or retry over HTTPS.

**The review view says the repo is not cloned.** Diffs are read from a clone on your machine. Click **Clone it**, or clone it under [Repos](Repos-and-Worktrees).

**An answer or comment cannot be sent.** The message says why, and your words are kept. If you have an unsubmitted review on GitHub, submit or discard it there before answering a thread. GitHub also refuses comments in a locked conversation.

**A review cannot be sent.** The message under the comments says why, and your comments stay on your machine. Common reasons: new commits arrived, a comment lost its place, or you have an unsubmitted review on GitHub, which you need to submit or discard there first.

**It says to look at the pull request first.** The connection broke while sending, so the review may have arrived. Check on GitHub before sending again.

**An assistant cannot use Octoloco.** Turn it on under **Settings → AI assistants**, and copy the JSON again if Octoloco was moved or reinstalled. If it says the repo has no clone, clone it under [Repos](Repos-and-Worktrees).

**Sync is slow or paused.** When little of your GitHub rate limit is left, syncing slows down, then pauses.
