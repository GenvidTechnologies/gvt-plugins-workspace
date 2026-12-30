# CLAUDE.md

## Purpose

This repository is a `gvt-fleet` workspace: the configuration and runtime folders of one coach and its team of Claude Code sessions, working on the issues of the GenvidTechnologies Claude Code plugin repositories through the `gvt-fleet` coordinator. Its GitHub project is GenvidTechnologies/1 (gvt-plugins).

The `gvt-fleet` CLI and the coach's skills are not here. They ship in the `gvt-fleet` plugin, from the public repository GenvidTechnologies/claude-code-plugin-gvt-fleet, which also holds the command reference, the design and the decision records. A CLI or skill change goes to that repository.

## Layout

| Path | Domain | Notes |
|---|---|---|
| `.github/workflows/ci.yml` | CI | The checks on each pull request. See [CI](#ci). |
| `config/repos.json` | configuration | The managed repositories and their project. Reference: `wiki/configuration.md` in the plugin repository. |
| `config/branches.json` | configuration | The coach's decisions about branches that no worker owns. |
| `wiki/issue-triage.md` | documentation | The triage contract that `/gvt-dev:triage-issues` reads. It is at the default path, so `.gvt-agent.json` has no override for it. |
| `state/`, `repos/` | runtime | Gitignored. Created by the CLI: the caches, the claims and the base clones. |

## Run the coach

Start Claude Code at the root of this repository and run `/gvt-fleet:coach`. The skill passes this folder as `--workspace`. Run one coach session per workspace, and never pass another workspace's folder.

Keep the clone outside any other workspace's folder tree. A workspace nested in another one's tree splits the hooks, which take the innermost workspace, from the CLI, which takes the outermost.

## Public repository

This repository is public. Every tracked file, issue, pull request and comment names only public repositories and no machine path or user folder. Before a commit, run the gvt-fleet plugin's private-name check from a checkout of the plugin repository: `node .github/scripts/private-names.mjs --root <this clone> .`.

Run the same check before filing an issue, a pull request or a comment on any public repository, this one or a managed one. Write the draft to a file and run the check in its `--files` mode, which reads files that git does not track: `node .github/scripts/private-names.mjs --files <draft file or folder>`. The mode needs a checkout of the plugin repository at v0.12.0 or later.

## CI

`.github/workflows/ci.yml` runs on every pull request and on a push to `main`. It fetches the gvt-fleet plugin at the release tag in `GVT_FLEET_REF` and runs three checks: the private-name scan, `gvt-fleet check-config` on `config/repos.json` and `config/branches.json`, and a JSON parse of every tracked `.json` file, `.gvt-agent.json` among them. CI does not replace the local private-name check: run it before each commit, because a pushed private name is public even when CI fails. When the workspace moves to a new plugin version, bump `GVT_FLEET_REF` in the same pull request. After the merge, read the open issues of this repository that have a `Deferred until` line. For each one whose release is now installed, end the wait as the "Dependencies" section of `wiki/issue-triage.md` describes.

- To run `check-config` locally on a worktree or a copy of this repository, set `CLAUDE_PLUGIN_DATA` to a temporary folder. `check-config` adds the folder it checks to the workspace registry of the machine, and a worktree listed there makes every later run report each repository as an overlap.
- To test that the private-name step fails, use a made-up machine path: a drive letter, a colon, then `/repos/`. Never use a real private name, because a pushed pull request is public even when CI fails.

## Safety rules

- Never run git in, or edit, a checkout that this workspace does not own. The coordinator works only in its own base clones under `repos/` and their worktrees.
- A worker session does not remove its own worktree: after the merge, the coach runs `gvt-fleet wrap <ref>`.
- Only `gvt-fleet install-hooks` writes `~/.claude/settings.json`.
- This repository is in its own managed set. `gvt-fleet dispatch` refuses one of its issues unless `--allow-self` is given. A worker runs in a worktree of the base clone, so its change reaches the main checkout only when that checkout pulls after the merge.

## Commits

- Subject line in the imperative mood.
- The body explains why, not what.
