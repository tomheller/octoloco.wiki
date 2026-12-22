# Troubleshooting

**Nothing shows up.** Check that at least one org is on (**Choose orgs…**) and that a sync has finished (the pill at the top right). Empty pages say what is missing.

**Not signed in / errors from GitHub.** Run `gh auth status`. **Settings → GitHub status** shows the account, scopes and rate limit.

**An org fails with single sign-on.** Authorize `gh` for that org; the banner links to the page.

**Clone fails.** SSH is used first. Set up your SSH key for GitHub, or retry over HTTPS.

**Snoozed entry in the sidebar does nothing.** There is no snoozed list yet. A snoozed PR returns when its time comes.

**Sync is slow or paused.** When little of your GitHub rate limit is left, syncing slows down, then pauses.
