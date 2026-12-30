---
type: convention
title: 'Issue Triage Conventions'
description: 'Project conventions that /gvt-dev:triage-issues reads: types, priorities, road block, labels, required fields, splitting, duplicates, dependencies and mutation recipes.'
---
# Issue Triage Conventions

> Project conventions consumed by `/gvt-dev:triage-issues`. The companion
> **access mechanics** (fetch queries, label names) live in the `bugTracker`
> block of `.gvt-agent.json`.
>
> This is the **flat-label variant**: one category label per issue, with no
> `priority/` or `area:` scheme. The bug category is `type:bug`, the bug label
> chosen for every gvt-plugins repository (#1).
>
> The skill and the analyst locate guidance by heading, so keep the section
> headings.

## Types

A single category label per issue:

- `type:bug` — incorrect behavior of this workspace's configuration or documents.
- `enhancement` — a new feature or an improvement.
- `documentation` — a docs-only gap or fix.
- `question` — a request for information (also the needs-info signal, see
  Required fields).

Set exactly one category label. A defect of the `gvt-fleet` CLI or of the
coach's skills belongs to GenvidTechnologies/claude-code-plugin-gvt-fleet.

## Priorities

**This repository has no priority labels.** A triaged issue carries no priority
field.

## Road block

Each open issue has a road block: the value of the single-select `Road block`
field of the `gvt-plugins` project (GenvidTechnologies/1). A road block is a
larger goal of the project, with a "done when". The project README lists the
goals. `Standalone` marks an issue that serves no larger goal.

Propose a road block for each triaged issue that stays open. Set it only with
approval, through the recipe "Set road block".

The "Set road block" recipe without `--apply` writes nothing. It prints the
options and the current value of the issue, so the analyst can run it to read
the options. Run it on a related issue to read that issue's road block.

Choose the road block in this order:

1. A follow-up in this repository of an issue of another repository takes the
   road block of that issue. When that issue is closed, take the road block of
   an open sibling, such as a follow-up of the same issue in its own repository.
2. Any other issue takes the goal that its outcome serves, from the project
   README.
3. An issue that serves no goal takes `Standalone`.

Observed in the triage of #7: #7 follows up
GenvidTechnologies/claude-code-plugin-gvt-fleet#89, which is closed. Its open
sibling GenvidTechnologies/claude-code-plugin-gvt-fleet#298 is in G16, so #7
took G16.

## Labels

- category — exactly one of `type:bug` / `enhancement` / `documentation` / `question`.
- `duplicate` — set on non-canonical members of a duplicate cluster.
- `question` — also used to flag missing info; cleared when supplied.
- `wontfix` — set only with explicit approval when an issue is closed as out of scope.
- `triaged` — set **last**, by the skill, when triage is complete.

The triager sets the category label. Reporters may suggest one.

## Required fields

Every triaged issue has enough to act on:

- A `type:bug` has a reproduction (steps or a failing case) and the expected and
  actual behavior. It names the `gvt-fleet` plugin version when the CLI is involved.
- Any other issue has a clear outcome, its motivation, and acceptance criteria
  as `- [ ]` rows under an `## Acceptance Criteria` heading.

When an essential is missing, add the `question` label and comment exactly what
is needed.

An issue whose work spans several repositories needs a survey of every
repository of `config/repos.json`, enabled or not:

1. Read the state that the issue changes in each repository. For a label, that is
   the label list, the open and closed issues that carry it, and the triage contract.
2. Put a table in the body with the work that each repository needs.
3. Write acceptance criteria that fail in each repository that still needs work.

Observed in the triage of #1: its criterion listed only open issues with the
label `bug`, so it already passed in 10 of 13 repositories. It did not cover
closed issues, and the table of the body left out three repositories whose
contract applies `bug`.

This repository is public. An issue title, body or comment names only public
repositories, and no machine path or user folder.

## Splitting

Split when one issue bundles unrelated concerns, or when its parts ship
independently. Prefer **sub-issues** when the parent is a tracking umbrella, and
**separate issues** when the parts share no parent. Keep the original as the
umbrella.

## Duplicates

Policy: **link, do not auto-close.** Choose the canonical issue (usually the
oldest with the best detail), add `duplicate` to the others, and comment
`Duplicate of #<canonical>` on each. Close a duplicate only with explicit
per-item approval.

## Dependencies

Express a dependency with a `Blocked by #<id>` line, in the body or in a comment
of the blocked issue. Write a reference to another repository as `owner/repo#N`:
a bare `#N` means an issue of this repository.

When an issue waits for a release of another repository, for example a change of
the `gvt-fleet` plugin that is merged but not yet tagged, write two lines:

```
Blocked by owner/repo#N
Deferred until <plugin> tags the release that ships the blocking issue above. Remove this line once that tag exists.
```

The reference check reads a wait stated in prose, such as "applies once the
release is installed", as no blocker, so the issue reads as ready. Before a body
is written, check the draft with the `issue-refs.mjs extract` script of the
triage skill, and confirm that it prints a `blocked-by` reference and the
deferral trigger.

Observed in the triage of #7: its body stated the wait for the release that ships
GenvidTechnologies/claude-code-plugin-gvt-fleet#89 only in prose, so the check
read #7 as ready while the installed plugin still refused the dispatch.

When the release is tagged, replace both lines with one:

```
No longer blocked: owner/repo#N ships in <version>.
```

Do not remove only the `Deferred until` line. The reference check then reads the
closed blocker as not shown to be released, and the issue stays blocked.

Observed in the second triage of #7: with only the `Deferred until` line removed,
the check read #7 as `blocked`. With the line above in place of both, it read #7
as `ready`.

## Mutation recipes

The exact commands the triage skill runs to apply **approved** changes. `{id}`,
`{type}`, `{otherTypes}`, `{canonical}`, `{other}`, `{title}`, `{tmpfile}`,
`{triagedLabel}`, `{needsInfoLabel}`, `{closeReason}` and `{roadBlock}` are
substituted by the skill.

When a recipe's set would be empty, omit its `--remove-label` flag.

`{otherTypes}` is the set `type:bug,enhancement,documentation,question`, written
out in full, with the label being added removed.

- Set category: `gh issue edit {id} --repo GenvidTechnologies/gvt-plugins-workspace --add-label "{type}" --remove-label "{otherTypes}"`
- Edit body: `gh issue edit {id} --repo GenvidTechnologies/gvt-plugins-workspace --body-file {tmpfile}` — the skill writes the approved new body to `{tmpfile}` first
- Read back body: `gh issue view {id} --repo GenvidTechnologies/gvt-plugins-workspace --json body --jq .body | tr -d '\r' | head -c -1 | diff - {tmpfile}` — prints nothing and exits 0 when the body on the issue equals `{tmpfile}`. `--jq` adds a final newline, which `head -c -1` removes
- Comment: `gh issue comment {id} --repo GenvidTechnologies/gvt-plugins-workspace --body-file {tmpfile}` — the skill writes the comment text to `{tmpfile}` first
- Flag missing info: `gh issue edit {id} --repo GenvidTechnologies/gvt-plugins-workspace --add-label {needsInfoLabel}` (pair with a Comment saying what is missing)
- Clear missing-info flag: `gh issue edit {id} --repo GenvidTechnologies/gvt-plugins-workspace --remove-label {needsInfoLabel}`
- Mark duplicate: `gh issue edit {id} --repo GenvidTechnologies/gvt-plugins-workspace --add-label duplicate` then `gh issue comment {id} --repo GenvidTechnologies/gvt-plugins-workspace --body "Duplicate of #{canonical}"`
- Close duplicate (only with approval): `gh issue close {id} --repo GenvidTechnologies/gvt-plugins-workspace --reason "not planned" --comment "Duplicate of #{canonical}"`
- Close as completed or not planned (only with approval): `gh issue close {id} --repo GenvidTechnologies/gvt-plugins-workspace --reason "{closeReason}"` — post the reason first through the Comment recipe; `{closeReason}` is `completed` or `not planned`
- Create split issue: `gh issue create --repo GenvidTechnologies/gvt-plugins-workspace --title "{title}" --body-file {tmpfile} --label "{type}"` — the skill writes the drafted split body to `{tmpfile}` first
- Link dependency: `gh issue comment {id} --repo GenvidTechnologies/gvt-plugins-workspace --body "Blocked by #{other}"`
- Set road block (only with approval): `gvt-fleet --workspace <workspace root> road-block GenvidTechnologies/gvt-plugins-workspace#{id} "{roadBlock}"`, where `gvt-fleet` is the CLI of the installed `gvt-fleet` plugin (`node <plugin root>/cli/bin/gvt-fleet.mjs`) and `<workspace root>` is the main checkout of this repository. `{roadBlock}` is the full name of an option, the first word of its name, or `Standalone`. Without `--apply` it is a dry run that prints the options and the current value. With `--apply` it adds the issue to the project when needed, writes the value and reads it back
- Stamp triaged: `gh issue edit {id} --repo GenvidTechnologies/gvt-plugins-workspace --add-label {triagedLabel}`

Read the labels back after this edit: confirm the issue now carries exactly the intended labels before it is stamped triaged.
