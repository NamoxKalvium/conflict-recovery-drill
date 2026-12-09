# Recovery Report — conflict-recovery-drill

This file documents the recovery of the checkout history in this repository. It was added on the branch `recovery/main-fix` as the file `RECOVERY.md` at the repository root, and `checkout.js` was not changed as part of this commit.

## Diagnosis

Upstream `main` was `ba3ac47`, with parent `0d42bc3`. The recovered history already in the repository is: `e74e7da` first commit, `677ef5b` feat: initial checkout and inventory system, `fb7f6b5` fix: resolve floating point rounding error, `0fbf8d4` chore: prepare for production, `fea73ef` feat: implement 10% global discount, `6f3eb9b` feat: integrate global discount logic with rounding fix, `3f1514d` feat: implement 5% tax calculation, `1c47c61` feat: integrate tax calculation logic into stable release, and `0d42bc3` docs: add recovery reports and validation test.

The broken state described in `INVESTIGATION_REPORT.md` was that commit `0565dcf`, merged from `integration`, contained raw conflict markers in `checkout.js`; commit `d050dd7` on `feature/discounts` was a work-in-progress commit with unresolved conflicts; the rounding fix `fb7f6b5` was cherry-picked onto `main` and also existed in the feature branches, so the same rounding logic existed in more than one place; and `feature/tax-v2` (`3f1514d`, 5% tax) and `feature/discounts` (`fea73ef`, 10% discount) both edited the same lines in `checkout.js`.

## The conflict in checkout.js

The conflict was in `checkout.js`, in the `checkout` function, between the 10% discount side from `fea73ef` and the 5% tax side from `3f1514d`. The resolution keeps both changes, in the order discount then tax then rounding. The correct final logic, already on `main`, is: total is the sum of the item prices, then total is total multiplied by 0.9 for the 10% discount, then total is total multiplied by 1.05 for the 5% tax, and the function returns `Math.round(total * 100) / 100`. The test case is $10.00, which becomes $9.00 after the discount and $9.45 after the tax.

A revert, not a reset, is the correct tool for a bad commit on shared `main`, because a reset would rewrite shared history that other people may already have pulled, while a revert adds a new commit that undoes the bad change without rewriting history. The cherry-pick of `fb7f6b5` was used to extract only the rounding fix, without merging a whole unfinished branch into `main`.

## Current state

The file facts are that this document is `RECOVERY.md` at the repository root, the branch is `recovery/main-fix`, and the base branch for the pull request is `main`. Main is now deployable, `test.js` passes with the expected result of $9.45, and no conflict markers remain in the repository.
