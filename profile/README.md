# Welcome to oeig-io

The purpose of this page is to get you from nothing to a working `~/code/oeig/` workspace: every repository you can access, the AI skills built from them, and a daily sync that keeps both current.

## Prerequisites

- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated to support maintaining repositories
- [Incus](https://linuxcontainers.org/incus/docs/main/tutorial/first_steps/) - to run containers
- An AI coding agent - pi or opencode

## Quick Start for New Users

Install and authorize the github cli `gh` command. This will be used below to clone all repositories you have access to.

Create an `~/code/oeig/` directory and `cd` to it.

Clone the following repository:

```
git clone https://github.com/oeig-io/repo-utils/
```

Sync the workspace. This clones every organization repository you have access to, pulls their latest updates, and refreshes the AI skills:

```bash
./repo-utils/workspace-sync.sh
```

Run it again any time you want the workspace current. `./repo-utils/workspace-sync.sh status` says what needs attention and why, and `./repo-utils/git-status-all.sh` shows every repository's branch and changes without changing anything.

## Setup

Create the `AGENTS.md` symlink at the repository root:

```bash
./repo-utils/agents-symlink.sh
```

## Keep the Workspace Current

Schedule the sync to run every morning. The `workspace-sync-tool` skill ([`repo-utils/workspace-sync-tool/SKILL.md`](https://github.com/oeig-io/repo-utils/blob/main/workspace-sync-tool/SKILL.md)) carries the systemd timer and crontab lines and says which to choose - or ask your agent to "schedule my workspace sync".

The sync only fast-forwards. Leave each repository in `~/code/oeig/` clean and on `main`, and make changes in a git worktree beside it (the `git-worktree-tool` skill); a repository you edit or commit in directly is reported every morning until the work moves.

## Getting Started

You can now ask your agent "please create id-01", or you can launch the following:

```
cd container-management && ./launch.sh configs/idempiere.conf id-02 && cd ..
cd idempiere-golive-deploy && ./deploy.sh id-01 && cd ..
```

Some `install-*.sh` scripts in `repo-utils/` refresh workspace skills from upstream sources (e.g., after `@apify/mcpc` upgrades or as upstream NixOS docs change). See the [`repo-utils` README](https://github.com/oeig-io/repo-utils#readme) for the full list.
