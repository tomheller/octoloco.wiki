# Getting started

## You need

- The [`gh` CLI](https://cli.github.com/), signed in (`gh auth login`). All GitHub data comes through it. The `read:org` scope is needed to list your orgs.
- `git`, for cloning and worktrees.
- To build from source: Node.js, pnpm, Rust and the [Tauri 2 prerequisites](https://tauri.app/start/prerequisites/).

There are no packaged releases yet.

## Install

```sh
git clone https://github.com/tomheller/octoloco.git
cd octoloco
pnpm install
pnpm tauri dev
```

On Linux, `pnpm install:local` builds the release app, links it to `~/.local/bin/octoloco` and adds a launcher entry. Run it again to update.

## First run

A short wizard walks you through four steps: check `gh`, choose your orgs, point Octoloco at your code folders, and run the first sync.

Only orgs you turn on are synced. Your personal account is in the list too. You can change the choice later under **Choose orgs…** in the sidebar.

![The org picker with a switch per org](images/orgs.png)
