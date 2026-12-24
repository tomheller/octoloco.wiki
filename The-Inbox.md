# The inbox

Every open PR you are involved in (author, reviewer, asked through a team, or mentioned) has one main reason, and the reason decides where it goes.

![The inbox in the light theme](images/inbox-light.png)

## Needs me

| Reason | Meaning |
|---|---|
| Review requested | You or your team were asked and you haven't reviewed |
| Re-review requested | You were asked again after your review |
| New commits | Commits were pushed after your last review |
| New replies | Someone replied in a thread you started |
| Mentioned | You or your team were @mentioned and you haven't answered |
| Changes requested | A reviewer requested changes on your PR |
| CI failing | Checks failed on your PR (see [ignored checks](Settings#checks-that-dont-count-as-ci-failing)) |
| Merge conflict | Your PR conflicts with its base |
| Unresolved threads | Someone replied in an unresolved thread on your PR |
| Ready to merge | Approved, CI green and mergeable |

## Waiting

Nothing for you to do yet: awaiting reviewers, awaiting the author, CI pending, behind base, or draft. You can set a follow-up reminder on a waiting PR.

## Pinned and Done

**Pinned** holds what you pinned. **Done** holds what you finished; a PR comes back by itself when someone else acts on it.

## Snoozed

**Snoozed** in the sidebar lists what you put off, until it comes back.

![The snoozed list](images/snoozed.png)

## Inbox zero

![Inbox zero](images/inbox-zero.png)

## When it syncs

On an interval (Settings), when the window gets focus, and when you refresh. The list is drawn from the local cache, so it opens at once and works offline.
