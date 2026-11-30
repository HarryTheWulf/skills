---
name: prove-acceptance-criteria
description: Prove each acceptance criterion on an issue against the checked-out branch, tick the proven ones on the tracker, report the proof.
disable-model-invocation: true
argument-hint: "[issue number]"
---

Prove, don't fix: this skill gathers evidence and ticks boxes. A criterion that fails stays unticked and goes in the report; the code is left alone.

## Steps

1. **Find the issue.** Use the argument; otherwise the leading number of the branch name (`n-short-summary`). Done when you have one issue number, or have asked the user for it.
2. **Read the criteria.** `gh issue view <n> --json title,body,comments`. Use the project's `docs/agents/issue-tracker.md` if it exists. Every checklist item under the acceptance criteria heading is a criterion; comments may refine them. Done when you can restate each criterion as one observable fact.
3. **Find the base and read the change.** The base is the open PR's `baseRefName` (`gh pr view --json baseRefName`), else the repo's default branch (`main`, `develop`, whatever `gh repo view --json defaultBranchRef` says). Fetch it, then read `git diff origin/<base>...HEAD` plus uncommitted changes. Done when you know which files each criterion touches.
4. **Prove each criterion.** Proof is something you observed this run: a test you ran passing (cite `file:line`), a command's output, code read at `file:line` for structural criteria, a screenshot or recording of the running app. Use the project's own commands (`justfile`, `package.json`, `AGENTS.md`) and its tools for driving the app (e.g. `axe` on iOS simulators). "Tested" criteria need the test to exist *and* pass, and to assert what the criterion says. Manual criteria: attempt them with whatever tooling can reach them; only leave one to the user when no tool can, saying exactly what to check. Done when every criterion is proven, disproven, or blocked with a stated reason.
5. **Tick the tracker.** Fetch the body fresh, flip `- [ ]` to `- [x]` for proven criteria only, write it back with `gh issue edit <n> --body-file`. Untick a ticked criterion you disproved. Touch nothing else in the body. Done when the issue's checkboxes match your verdicts.
6. **Report.** Output the table below, then one line per unproven criterion on what would close it. Nothing else.

## Report

| # | Criterion         |   | Proof                                                   |
|---|-------------------|---|---------------------------------------------------------|
| 1 | short restatement | ✓ | `FooTests.swift:42` `mergeKeepsFurtherDeveloped` passes |
| 2 | short restatement | ✗ | tapping X opens Y, not Z (screenshot `/tmp/…/x.png`)    |
| 3 | short restatement | ⏸ | needs two real devices; check A then B                  |

Proof cells are terse: what you ran or read and what it showed, with `file:line`, a command, a screenshot path, or a small text diagram when that proves it faster than words.
