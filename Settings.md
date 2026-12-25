# Settings

Open with **Settings** in the sidebar.

![Appearance and notification settings](images/settings.png)

## Appearance
Theme (system, light, dark) and accent colour. Applied at once.

## Notifications
Off by default. You can choose which reasons notify, add a sound, set quiet hours, or get one daily digest.

## Claude Code review
The prompt "Open in Claude" starts with. Placeholders: `{url}`, `{repo}`, `{number}`, `{title}`.

## AI assistants
Lets an assistant you connect read your PRs and prepare comments. Off by default. See [AI assistants](AI-Assistants).

## Sync & commands
Click **Save** after changing these. If you leave with unsaved changes, Octoloco asks whether to save or discard them.

![Sync and command settings](images/settings-sync.png)

| Setting | What it does |
|---|---|
| Stale days | Marks a PR with no activity this long as stale; 0 turns it off |
| Sync interval | How often GitHub is asked for changes |
| Closed-PR check | How often vanished PRs are checked for merged or closed |
| Code root | Where clones go |
| Muted bots | Their activity never brings a PR back |
| Hide draft pull requests | Removes drafts, yours included, from the lists and counts; pinned ones stay |
| Editor, Terminal | Commands used to open a worktree, each with a **Test** button |

## Checks that don't count as CI failing

For checks that stay red until someone reviews, such as an owners check. One per line: the job name or `workflow / job`, not case-sensitive, `*` matches any text. It applies from the next sync. Other failing or running checks still count, and the Checks tab still lists everything.
