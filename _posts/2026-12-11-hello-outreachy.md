---
title: "Week 1: Starting my Outreachy internship with Git"
date: 2026-12-11 20:39:33 +0000
categories: [FOSS, Outreachy, Git]
tags: [git, outreachy, c, open-source]
---

This week was the first week of my Outreachy internship with the Git project. I'm working on [improving how command arguments and options are scanned and parsed](https://lore.kernel.org/git/20261108220636.306-1-herroyalpriestess@gmail.com/), mentored by Christian Couder and Siddharth Asthana.

## The project in short

Git has a standard API for command-line options, `parse_options()`. It gives commands consistent usage text, error messages, `--help`, abbreviations, `--no-` forms and shell completion. Some commands still parse their arguments by hand, so the same option can behave differently from one command to the next, and the parsing is harder to maintain and test.

Christian's early-scan series, now in master, added a shared helper for commands that must look at options before the real parse. My part is moving hand-written parsing to `parse_options()`, with tests and review on the mailing list. I'm starting with `git bisect`.

`cmd_bisect()` already calls `parse_options()`, but only to find out which subcommand was requested. After that, `bisect_start()`, `bisect_run()` and `bisect_terms()` parse their own arguments by hand. The goal is for each of them to call `parse_options()` with its own option table, one subcommand at a time.

## What I've done so far
* Re-read `parse-options.c`, `parse-options.h`, `api-parse-options.adoc` and `builtin/bisect.c`, and looked at `git stash` as a model for how a command calls `parse_options()` separately in each subcommand.

* Recorded how `bisect_terms()` and `bisect_run()` behave on a master build, and checked which cases `t6030-bisect-porcelain.sh` already covers.

* Worked out which flags each subcommand needs: `bisect_run()` needs `PARSE_OPT_STOP_AT_NON_OPTION`, and `bisect_start()` needs `PARSE_OPT_KEEP_DASHDASH` plus a copy of the original arguments for `BISECT_LOG`.

* Started the tests-only branch `bisect1`. It is not pushed yet (see below).

## What is blocking me
I'm not blocked on anything. I did not finish the `bisect1` tests branch this week: building the baseline and mapping what `t6030` already covers took longer than I planned. I will push it by Monday.

## What I find difficult
* `bisect run` takes a command whose own arguments may start with `-`, so the parsing must not treat them as bisect options.
* `bisect_start()` separates revisions from pathspecs with `--` and writes its arguments to `BISECT_LOG`, which `bisect replay` reads back, so the original arguments must be preserved.
* Once bisect uses `parse_options()`, abbreviations and `--no-` forms that are rejected today may start being accepted. I need to decide whether that's acceptable and say so in each commit message.
* I still don't know whether `bisect` needs `early_scan_options()` (the helper that looks at a few options before the real parse), or whether a second `parse_options()` call per subcommand is enough.

## Plan for next week
* Finish and push `bisect1`, covering `BISECT_LOG` and `BISECT_NAMES` contents, `terms --term-old/--term-new`, `start -h`, and `run -- cmd` and `run --unknown`.
* Share it with my mentors for review before sending anything to the list.
* Once they confirm the target, start converting `bisect_terms()`, then `bisect_run()`.

Thank you for reading!

Till next time,

💐
