---
status: accepted
date: 2026-12-11
decision-makers: willdurand, diox, jasonBirchall, rpl
---

# Use GitHub Actions for CI in every repository

## Context and Problem Statement

Our repositories have run CI on different services over the years, and some use
a mix of GitHub Actions and CircleCI. Each service has its own configuration
language, secrets, permissions and failure modes, so contributors and
maintainers have to know all of them, and shared workflows can't be reused.

Which CI service should every add-ons repository use?

## Decision Drivers

- One system to learn, maintain and secure.
- CI lives next to the code and the pull requests, where contributors already
  are.
- Workflows and actions can be shared across repositories.

## Considered Options

- GitHub Actions everywhere
- CircleCI everywhere
- A mix, chosen per repository

## Decision Outcome

Chosen option: "GitHub Actions everywhere", because it is integrated with
GitHub, which we already use for code and reviews, and it lets us share
reusable workflows. Repositories still on CircleCI, or on a mix, are migrated
to GitHub Actions and their CircleCI configuration is removed. New
repositories start on GitHub Actions.

### Consequences

- Good, because there is one CI system, with one place to look when a build
  fails.
- Bad, because every repository still on CircleCI needs a migration, which
  includes secrets and deploy steps, not only test jobs.

## More Information

This is the same kind of cleanup as
[ADR 0003](0003-name-the-default-branch-main.md): converging old repositories
on one convention.
