---
status: accepted
date: 2026-12-11
decision-makers: willdurand, eviljeff
---

# Name the default git branch `main` in every repository

## Context and Problem Statement

Some add-ons repositories use `main` as their default branch, while older ones
still use `master`. Moving between repositories means remembering which is
which, and CI workflows, deploy tooling, scripts and docs that name the branch
have to be written per repository.

We already agreed to converge on `main` once. In June 2020, [issue 1212][issue]
proposed it and the team was willing, with a plan to start with smaller
repositories. Nobody owned the rollout, the issue went stale, and the decision
was lost.

Which name should the default branch of every repository have?

## Decision Drivers

* Consistency, so shared workflows, scripts and docs can assume one name.
* `main` is already the default for new repositories on GitHub and in current
  git.
* Renaming an existing repository should stay cheap.

## Considered Options

* Use `main` everywhere, renaming the old `master` branches
* Keep each repository's current default branch
* Use `master` everywhere

## Decision Outcome

Chosen option: "Use `main` everywhere", because it is the only option that ends
with one name and needs no exception for new repositories.

New repositories use `main`. Existing ones are renamed in December 2026, as
part of the yearly maintenance we do across repositories. GitHub's [branch
rename][rename] redirects the old name, retargets open pull requests and updates
branch protection, but not workflow triggers, deploy configuration, docs or
local clones; whoever renames is responsible for those.

### Consequences

* Good, because shared tooling and docs need no per-repository exceptions.
* Bad, because every rename needs a checklist, and a missed reference fails
  quietly. Local clones need `git branch -m master main && git fetch origin &&
  git branch -u origin/main main`.
* Neutral, because the rollout stalled once for lack of an owner. Doing it in
  December 2026, as part of the yearly maintenance, gives it one.

## Pros and Cons of the Options

### Use `main` everywhere

* Good, because it gives one name, including for future repositories.
* Bad, because of the one-off cost of renaming each old repository.

### Keep each repository's current default branch

* Good, because there is no migration work.
* Bad, because the inconsistency becomes permanent.

### Use `master` everywhere

* Good, because the older repositories need no change.
* Bad, because every new repository would need a deliberate override of the
  git and GitHub default.

[issue]: https://github.com/mozilla/addons/issues/1212
[rename]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/renaming-a-branch
