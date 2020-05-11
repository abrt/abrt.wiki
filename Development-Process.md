# Branches
## Topic branches
All new change proposals (features and bug fixes) live in topic branches (the standard GitHub workflow) until promotion to unstable (merge to `master`).

## `master` (mainline development)
Melting pot for promoted features and bug fixes. Promotion to stable happens at release time (merge to `stable`).

## `stable` (release branch)
Strictly for bug fixes during the development cycle.

# Development Cycle
Every new change is presented as a topic branch, the promotion of which to unstable is at the discretion of each reviewer (barring any conflicts) with the following exceptions:

  * Features are mixed with bug fixes - split them up
  * The changes fail to build - fix them

Bug-fix branches are *merged* (cherry-picking is not merging and destroys any history, leading to broken merges in the future) into both `master` and `stable` (preferrably by creating two pull requests for both branches), while features stew in `master` until a consensus is reached about ending the cycle and starting anew (unless the cycle is time- or feature-based). At the end of the cycle, `master` is merged into `stable` and a release is cut.