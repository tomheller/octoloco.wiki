# Search and filters

Press `/` and type. Plain words search titles and more; keys narrow the list.

![Suggestions while typing author:](images/search.png)

| Key | Example |
|---|---|
| `repo:` | `repo:acme/api` |
| `org:` | `org:acme` |
| `label:` | `label:billing` |
| `author:` | `author:priya-r` |
| `reason:` | `reason:ci-failing` |
| `age:` | `age:>3d`, `age:<12h` |
| `is:stale` | no activity for a while |
| `account:` | only with two or more accounts |

Values of the same key are alternatives; different keys must all match. Active filters show as pills above the list. **Save current filter** in the sidebar keeps one under a name.

Clicking an org in the sidebar is a shortcut for `org:`; click it again to clear.

![The inbox narrowed to one org](images/org-filter.png)

## Command palette

`Ctrl/Cmd K` jumps to a PR by title, repo, org, label or author. Type `>` for actions on the selected PR.

![The command palette](images/palette.png)
