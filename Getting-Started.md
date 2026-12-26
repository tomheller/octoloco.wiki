# Getting started

## You need

- The [`gh` CLI](https://cli.github.com/), signed in (`gh auth login`). All GitHub data comes through it. The `read:org` scope is needed to list your orgs.
- `git`, for cloning and worktrees.

## Install

Download the file for your system from the [latest release](https://github.com/tomheller/octoloco/releases/latest):

| System | File ending in | First start |
|---|---|---|
| Windows | `x64-setup.exe` | If Windows warns, choose **More info**, then **Run anyway** |
| macOS, Apple silicon | `aarch64.dmg` | Try to open it once, then choose **Open Anyway** under **System Settings → Privacy & Security** |
| macOS, Intel | `x64.dmg` | The same |
| Debian, Ubuntu | `.deb` | |
| Other Linux | `.AppImage` | Make it executable first |

The warnings appear because the apps are not signed with a Microsoft or Apple certificate. Octoloco is developed on Linux; the Windows and macOS apps have had little testing. Please [report what breaks](https://github.com/tomheller/octoloco/issues).

### Updates

Octoloco looks for new versions and offers to install them. It never installs one without asking. You can check by hand or switch this off under **Settings → About & updates**.

### Build it yourself

You need Node.js, pnpm, Rust and the [Tauri 2 prerequisites](https://tauri.app/start/prerequisites/).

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
