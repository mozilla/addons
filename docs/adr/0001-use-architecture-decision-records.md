---
status: accepted
date: 2026-12-10
decision-makers: willdurand
---

# Use architecture decision records

## Context and Problem Statement

The add-ons code lives in many repositories, and this one is the general root
project for them. Choices that affect several of them (hosting, deployment,
shared conventions) are expensive to reverse, yet they are written down
nowhere except, at best, in a pull request description or a chat thread. The
people who made them will not always be the people maintaining the code.

Should we record the decisions that shape our projects, and if so, where?

## Decision Drivers

- The reasoning has to outlive the people. Mozilla teams change, and
  whoever maintains this code next wasn't in the room.
- Reviewers need something to point at. "Why not X?" should have an answer
  that isn't a Slack thread.
- The cost of writing has to be low, or it won't happen.
- Whatever we choose should be familiar to engineers arriving from other
  Mozilla repositories.

## Considered Options

- Architecture decision records (ADRs) in the repository
- Design documents in a shared drive or wiki
- Rely on pull request descriptions and commit messages
- Record nothing

## Decision Outcome

Chosen option: "ADRs in the repository", because a decision log that lives
next to the code is reviewed like code, versioned like code, and found by
the people reading the code. The other options either drift away from the
repository or capture the "what" without the "why not".

The practice comes from Michael Nygard's 2011 post, [Documenting
Architecture Decisions][nygard]. The parts of it we are adopting are:

- One decision per file, numbered, kept in `docs/adr/`.
- Each record states the context, the options, the choice, and its
  consequences, including the bad ones.
- A record is immutable once accepted. A reversal is a new record that
  supersedes the old one. Martin Fowler's [summary][fowler] and the UK
  Government Digital Service's [standard][gds] both make this the central
  rule, and the reasoning is the same as for git history: a log you can
  rewrite is a log you can't trust.

This is also the established practice at Mozilla. [fxa][] has kept ADRs in
`docs/adr/` since 2019, the Mozilla.org web team keeps [bedrock][]'s in its
platform docs, and the mozilla-services projects ([tecken][], [socorro][])
each publish a decision log. Engineers arriving from those projects will
recognise the shape.

The file format is a separate decision, recorded in
[ADR 0002](0002-use-madr-format.md). The day-to-day process (when to write
one, numbering, statuses) is in [docs/adr/README.md](README.md).

### Consequences

- Good, because a reviewer can ask "is there an ADR for this?" and the
  answer is a file, not a conversation.
- Good, because rejected options stay visible, so the same evaluation isn't
  repeated.
- Bad, because it is one more thing to remember when opening a PR. The
  README's "when to write one" list is deliberately short to keep the cost
  low.

### Confirmation

A PR that makes a hard-to-reverse change without an ADR, or without a
pointer to the ADR that already covers it, should be sent back in review.

## Pros and Cons of the Options

### ADRs in the repository

- Good, because they are versioned, reviewed, and greppable with the code.
- Good, because the format forces the rejected options to be written down.
- Bad, because they are one more artefact to maintain. (Mitigated by
  keeping the bar for writing one high.)

### Design documents in a shared drive or wiki

- Good, because they are easy to write collaboratively and allow comments
  inline.
- Bad, because they drift. Nobody links a wiki page from a PR, and nobody
  finds it from the code.
- Bad, because they are not reviewed with the same rigour as a PR.

### Pull request descriptions and commit messages

- Good, because we already write them, so there is no new habit to form.
- Bad, because they record what changed, not what was considered and
  rejected.
- Bad, because they are scattered. Finding "the decision about X" means
  knowing which PR to look in.

### Record nothing

- Good, because there is nothing to learn or maintain.
- Bad, because this is the current state, and the current state is that
  the reasoning exists only in people's heads.

## More Information

Sources consulted for this decision:

- Michael Nygard, [Documenting Architecture Decisions][nygard] (2011). The
  origin of the practice and still the best short explanation.
- Martin Fowler, [Architecture Decision Record][fowler]. A summary with the
  immutability and supersession rules.
- [adr.github.io][adr]. The community home for ADR practices, templates,
  and tooling.
- UK Government Digital Service, [Architecture decisions][gds]. A worked
  example of an organisation-wide standard.
- Mozilla precedent: [fxa][], [bedrock][], [tecken][], [socorro][].

[adr]: https://adr.github.io/
[bedrock]: https://github.com/mozmeao/platform-docs/tree/main/docs/architecture/decisions
[fowler]: https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html
[fxa]: https://github.com/mozilla/fxa/tree/main/docs/adr
[gds]: https://gds-way.digital.cabinet-office.gov.uk/standards/architecture-decisions.html
[nygard]: https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
[socorro]: https://socorro.readthedocs.io/en/latest/adr_log.html
[tecken]: https://tecken.readthedocs.io/en/latest/adr_log.html
