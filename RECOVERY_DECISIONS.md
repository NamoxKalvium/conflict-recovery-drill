# Conflict Recovery & Integration Decisions

## What Was Broken

During diagnosis with `git log --oneline --all --graph`, `git branch -a`, and `git status`, several critical issues were identified across the repository that made `main` undeployable ahead of release day. First, commit `5ffd1a5` (`unstable merge of feature/discounts`) was merged from the `integration` branch directly onto `main`, introducing raw Git conflict markers (`<<<<<<< HEAD`, `=======`, `>>>>>>> feature/tax-v2`) into `checkout.js`. Because JavaScript cannot parse conflict markers, any attempt to load or execute `checkout.js` on `main` throws a `SyntaxError`, which is an immediate production outage risk.

Second, commit `619d87e` (`fix conflicts partially - WIP`) on `feature/discounts` recorded an unresolved merge conflict with a vague work-in-progress message rather than resolving the conflicting discount and tax logic. Merging that WIP commit into `integration` and then `main` propagated broken code across multiple branches. Third, `feature/tax-v2` (`b1383d2`) and `feature/discounts` (`f387d80`) both edited the `checkout(items)` function in `checkout.js` without syncing with `main` or `bugfix/rounding` (`f4980f1`), causing the branches to drift and collide on the same lines. Finally, commit `5640966` (`chore: prepare for production`) was pushed directly to `main` alongside a cherry-picked copy of `bugfix/rounding` (`f4980f1`), bypassing code review and creating fragmented history without any automated verification.

## Recovery Actions Taken

To isolate the recovery work and keep `main` untouched during remediation, I checked out `main` and created the required recovery branch with `git checkout -b recovery/main-fix`. Next, I ran `git revert -m 1 5ffd1a5` (commit `3769cf2`) to safely undo the broken `integration` merge on `main`. I chose `git revert` rather than `git reset` because `5ffd1a5` is already on shared `main` and may have been pulled by other engineers; rewriting shared history with `git reset` would cause divergence and force-push conflicts for the team, whereas `git revert` preserves history while cleanly restoring `checkout.js` to the working rounding-fix state.

Because `feature/discounts` contained the broken WIP commit `619d87e`, merging `feature/discounts` directly would have reintroduced conflict markers. Instead, I used `git cherry-pick f387d80` (commit `66dbd48`) to extract only the clean 10% global discount commit onto `recovery/main-fix`, resolving the small overlap with the existing rounding fix so both behaviors remained intact. After that, I ran `git merge feature/tax-v2` to integrate `b1383d2` (the 5% tax calculation) and resolved the resulting merge conflict in `checkout.js` (commit `3be87f4`). Finally, I added `test.js` and ran `node test.js` to verify that a `$10.00` item yields `$9.45` (`SUCCESS: Calculation is correct.`).

## Conflict Resolution Decisions

When `git merge feature/tax-v2` ran, Git reported a content conflict in `checkout.js` inside the `checkout(items)` function. The `HEAD` side (`recovery/main-fix`) applied the 10% global discount (`total = total * 0.9`) followed by the floating-point rounding fix (`Math.round(total * 100) / 100`), while the incoming `feature/tax-v2` branch (`b1383d2`) applied a 5% tax (`total = total * 1.05`) without the discount or rounding fix.

Both sides represented valid, required release features, so I rejected an "ours-only" or "theirs-only" resolution and combined all three operations in the correct business order: first apply the 10% discount (`total = total * 0.9`), then apply the 5% tax (`total = total * 1.05`), and finally round the result to two decimal places (`Math.round(total * 100) / 100`). For a `$10.00` item, this produces `$9.00` after the discount and `$9.45` after tax, which passes `node test.js`.

## Repository State After Recovery

Once this pull request is merged, `main` will be clean, syntactically valid, and deployable, with `node test.js` passing and no conflict markers remaining anywhere in the codebase. The commit history on `recovery/main-fix` clearly documents each recovery step (`3769cf2` revert, `66dbd48` cherry-pick, and `3be87f4` merge conflict resolution) so any engineer can trace how the final `checkout.js` was assembled. The remaining branches (`feature/discounts`, `feature/tax-v2`, `bugfix/rounding`, and `integration`) can be safely left untouched or deleted after merge because their valid changes have been cleanly integrated into `recovery/main-fix` without altering their history.
