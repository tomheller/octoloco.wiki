# Orgs, workspaces and accounts

## Orgs

**Choose orgs…** turns syncing on or off per org. New orgs start off.

## Workspaces

A workspace is a named view of your repos, for example one team or client. Selecting it in the sidebar narrows the inbox; `g` then `1`–`9` switches. On the same page you can mute a repo (its PRs stay out of the inbox) or ignore it (not synced at all).

![The workspaces page](images/workspaces.png)

## Several GitHub accounts

Only `gh`'s active account syncs until you switch another on under **Settings → GitHub accounts**. Sign the extra account in with `gh auth login` first. Each PR is judged as the account that owns its org, and each row shows which one that is.
