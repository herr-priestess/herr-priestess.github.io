---
title: "Week 2: One sub-command at a time"
date: 2026-12-19 16:39:33 +0000
categories: [FOSS, Outreachy, Git]
tags: [git, outreachy, c, open-source]
---

Last week I had a baseline and a look at how `git stash` handles its subcommands. This week I did my first conversion.

## What I did: bisect 1, 2 

I pushed [bisect1](https://github.com/herr-priestess/git/tree/bisect1), a tests-only branch that records how `git bisect terms`, `run` and `start` parse their arguments today, including the surprising cases. If the conversion changes any of them, it will show up in the diff instead of slipping in.

Following Christian's review, I'm working on one subcommand at a time, the only exception being when something is shared between them. 
The order is `terms`, `run`, `start`. So [bisect2](https://github.com/herr-priestess/git/tree/bisect2) is the next version of `bisect1`, narrowed to `terms`. The `run` and `start` tests will come back when I reach those subcommands.

Christian also encouraged me to be opinionated about what I consider surprising behavior: if it looks like a bug, say it's a bug. The workflow is to land it as `test_expect_failure`, fix it in a separate commit that flips the test to `test_expect_success`, and only then convert.[^footnote] That way, anyone who disagrees can say so early.

So I re-triaged last week's four points. Four are bugs: a failed `start` leaves state behind, `run --reset-when-found` with no command leaves state behind, a lone pathspec or a typed `--` ends up in `BISECT_NAMES`, and `start -h` treats `-h` as a pathspec. The one I want to keep and document is `start --reset-when-found found` treating `found` as a pathspec, because `--reset-when-found` takes no separate value. I haven't written these fixes yet. They belong to `run` and `start`.

`bisect2` has the `terms` work: tests, a small prep change, and the conversion.

## Converting `bisect terms`

The prep change came from something I didn't expect. `cmd_bisect()` removes the subcommand name from `argv` before calling `cmd_bisect__terms()`. But `parse_options()` treats `argv[0]` as the command name and skips it, so a converted subcommand would silently ignore its first option. My `--term-old` test caught it when I first converted. The fix is to keep the name in `argv` and make each unconverted subcommand remove it itself. Each later conversion deletes its own line.

The conversion itself is small. `bisect_terms()` used to take an option string and compare it by hand against the four spellings. Now it takes an enum, and `parse_options()` does the matching. `--term-good` and `--term-old` are the same mode, as are `--term-bad` and `--term-new`, using `OPT_CMDMODE`.

What changes for people and scripts that call `bisect terms` with unusual arguments:

* `--term-good --term-bad` is now "options ... cannot be used together", exit 129. Before it was "requires 0 or 1 argument", exit 1.
* `--term-good --term-old` is now accepted, because they are the same mode. Before it was an error.
* `--no-term-good` is now "unknown option", exit 129, instead of "invalid argument", exit 1.
* `-h` prints usage and exits 0.
* An argument that isn't an option is rejected with "requires 0 arguments", exit 1.

The replay path calls `bisect_terms()` too, so it had to learn the enum. It still ignores extra arguments and unquoted arguments on a `terms` line, as before. I consider both to be bugs, but only people who hand-edit replay logs are affected, since `git bisect log` never writes `terms` lines. It could be changed in a separate patch if necessary.

I also thought about a shared helper for the option-name matching between `cmd_bisect__terms()` and the replay path. On its own it wouldn't help much, since the names are still spelled in two places. I can send it as a follow-up if my mentors think it matters.

## Things I got wrong along the way

I spent a while testing against the system `git` without noticing. `git bisect terms` kept printing the old messages and I thought my code was broken. It was fine. `which git` pointed to `/usr/local/bin/git`, not my build. Now I use `./bin-wrappers/git` for manual checks. `t6030` itself is not affected, since the test library uses the built binary.

## How I crosscheck my work

`git rebase -x` runs a command after every commit:

`git rebase -x 'make -j$(nproc) DEVELOPER=1 && cd t && ./t6030-bisect-porcelain.sh' master`

If a commit fails, the rebase stops there. I fix it, `git commit --amend`, and `git rebase --continue`. It keeps every commit passing on its own.

## Blockers

None. It's the holiday season, so I expect reviews to be slower than usual.

## Plan for the next two weeks

* Address review comments on `bisect2` when they come in.
* Start on `run`, with the bug fixes that come before its conversion, then `start`.

Till next time,

💐

[^footnote]: Call a bug a bug, and not a butterfly 🦋
