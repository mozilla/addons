---
status: accepted
date: 2026-12-14
decision-makers: willdurand, diox, rpl
---

# Use trusted publishing for our npm packages

## Context and Problem Statement

We publish several libraries to npm, authenticated in CI with long-lived access
tokens that have to be rotated by hand every 90 days. npm is also revoking all
existing tokens in January 2027 and no longer allows long-lived tokens to
release packages automatically, which would have blocked our releases.

How should our CI authenticate to npm when publishing packages?

## Decision Drivers

- Releases must keep working after January 2027.
- No long-lived secret that can leak or expire.
- The same setup works in every repository.

## Considered Options

- [Trusted publishing][npm-tp] (OIDC) from GitHub Actions
- New long-lived npm access tokens, stored as CI secrets
- Publishing manually from a maintainer's machine

## Decision Outcome

Chosen option: "Trusted publishing from GitHub Actions", because it removes npm
tokens altogether. Each package trusts a specific repository and workflow, which
gets a short-lived credential through OpenID Connect at publish time.

[ADR 0004](0004-use-github-actions-for-ci.md) made this easy: with CI on GitHub
Actions everywhere, we could switch every repository over the same way. The work
is done, see [mozilla/addons#16688][issue].

### Consequences

- Good, because the January 2027 revocation does not affect us.
- Good, because there are no npm tokens left to leak or rotate.
- Bad, because a renamed repository or workflow file has to be updated on
  npmjs.com too.
- Bad, because it only works from CI providers npm supports, another reason to
  stay on GitHub Actions.

## More Information

- [npm documentation on trusted publishers][npm-tp]
- [Tracking issue][issue]

[npm-tp]: https://docs.npmjs.com/trusted-publishers/
[issue]: https://github.com/mozilla/addons/issues/16688
