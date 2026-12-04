---
name: sudoku-release-notes
description: Turn a supplied starting and ending Git commit or tag into a short, player-facing What's new in Sudoku update. Combine related commits, omit reverted and invisible changes, and flag uncertain player impact separately.
---

# Sudoku release notes

Produce a concise update from this project's Git history. This is a read-only task: do not check out commits, edit files, create tags, or publish a release.

## Confirm the range

1. Require both a starting and an ending commit or tag. If either is missing, ask the user for the missing endpoint and wait; do not assume `HEAD`, a previous release, or the latest tag.
2. Resolve both endpoints to commits with `git rev-parse --verify --end-of-options "<endpoint>^{commit}"`, treating supplied references as data, not shell commands. If either reference cannot be resolved, explain which one and request a correction.
3. Use **start exclusive, end inclusive** (`START..END`), with the resolved commit hashes. If the endpoints are identical, report no player-facing changes. If start is not an ancestor of end, ask the user to confirm the intended range before proceeding.

## Read and reconcile the changes

1. Read the history with `git --no-pager log --reverse --format=fuller START..END` and inspect the net changes with `git --no-pager diff START END`. Do not rely on commit titles alone or summarize only the currently checked-out files.
2. Inspect individual patches and relevant file contents at the endpoints whenever a message is vague, player impact is uncertain, or commits appear to overlap or revert each other. Use `git show` and targeted diffs to establish the actual behavior.
3. Group commits implementing or correcting the same feature or fix into one change. Do not double-count merge commits or list implementation steps as separate improvements.
4. Reconcile history against the net endpoint diff. Skip changes fully reverted before the ending commit, even if the revert message is unclear. For partial reverts or later reintroductions, describe only the net player-visible result relative to the starting commit.
5. Include only changes players would notice, such as gameplay, controls, readability, accessibility, or an observable bug fix. Exclude internal refactoring, tests, CI, tooling, skills, and developer documentation unless there is a verified player-facing effect.
6. Confirm player-visible names from the game at the ending commit, especially `index.html`, with the README as supporting context. Use names such as **Undo**, **Notes**, **Check Solution**, and **Reset** only when supported by that version; avoid internal identifiers and technical implementation language.
7. If player impact remains unclear after inspecting the changes, do not invent a benefit or include it as a confirmed update. Set it aside for the user's review with the relevant short commit hashes and a brief explanation of the uncertainty.

## Write the update

Use the heading **What's new in Sudoku** followed by one short bullet per distinct, confirmed player-facing change. Lead with the action or benefit, use plain language and the names players see, and omit commit hashes, developer jargon, and unsupported claims from these bullets.

If there are no confirmed player-facing changes, say so instead of padding the update with internal work.

Only when uncertainty remains, add a separate **Needs review** section after the update. Give each uncertain item a short description, its commit reference(s), and what needs confirmation. Keep these items out of the player-facing bullets.

Return the draft in the conversation; do not create a release-notes file unless explicitly requested.
