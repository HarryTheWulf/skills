---
name: tidy-history
description: Rewrite a branch's commits so each change lands once, in its final form, in its own scoped commit.
argument-hint: "[branch or issue number; defaults to current branch]"
---

Tidy the branch's history so a reader sees each change land once, in its final form. Many commits are fine; churn is not. Each commit should be scoped to one change, so split a commit that mixes unrelated changes rather than leaving it bundled.

## 1. Find the range

* Target: the argument (a branch, or issue `n` -> branch `n-*` / worktree `.claude/worktrees/n`), else the current branch.
* Base: `git merge-base <target> origin/main` (fetch first).
* Refuse if the target is `main`, or any commit in range is already on `origin/main`. Rewriting shared history needs the user's explicit go-ahead.
* Working tree must be clean. Record `ORIG=$(git rev-parse HEAD)`. Make no backup branch or ref: `ORIG` and `git reflog` are enough to get the old history back.

Done when: base, range and `ORIG` are known.

## 2. Map the churn

For every commit in range read `git show --stat` and the diff. Group hunks by what they touch (file, function, concept), then classify each group:

* **Vanishing**: added then removed (`Add A`, `Remove A`) -> drop both.
* **Rework**: modified more than once (`Add A`, `Tweak A`, `Fix A`) -> fold every later change into the earliest commit that introduces A.
* **Revert pairs**: a commit and its revert -> drop both.
* **Review fixups**: "apply the review", "address feedback" -> split by the commit each hunk corrects, fold each piece into it.
* **Mixed**: one commit bundles separate changes (a feature plus an unrelated refactor, a rename, a config tweak) -> split into one commit per change, each reviewable and revertable on its own.
* **Standalone**: a genuinely separate change -> keep.

Folding still applies after splitting: each scoped change lands once, in its final form. Don't split for the sake of it; split when a reader would otherwise have to untangle two concerns in one diff. Order scoped commits so each builds on the last (e.g. refactor before the feature that needs it).

Done when: every commit in range is assigned to keep, split, fold-into-X, or drop, and every hunk of a split commit has a home.

## 3. Rewrite

* Prefer non-interactive rebase: `git commit --fixup=<sha>` per piece, then `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash <base>`. To split a commit, extract each piece as a patch and stage it with `git apply --cached` (interactive `git add -p` is unavailable).
* Resolve conflicts towards the final state of `ORIG`.
* Give each commit from a split its own subject; commit them in the order planned in step 2.
* Reword surviving commits so each subject describes what that commit now does, following the repo's commit conventions (issue prefix, length).

Done when: `git diff $ORIG HEAD` is empty. A non-empty diff means the rewrite changed the code: fix it before going on.

## 4. Verify and hand back

* Run the repo's lint and type check (or build) on the new tip; if there are errors, then run them on intermediate commits too if cheap.
* Show the new `git log --oneline <base>..HEAD`, and give `ORIG` in case the old history is wanted back (`git reset --hard $ORIG`, or find it in `git reflog`).
