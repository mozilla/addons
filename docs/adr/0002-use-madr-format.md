---
status: accepted
date: 2026-12-10
decision-makers: willdurand
---

# Use the MADR format for decision records

## Context and Problem Statement

[ADR 0001](0001-use-architecture-decision-records.md) decided to keep
architecture decision records in this repository. Which format and
structure should they follow?

## Decision Drivers

- Cheap to write. If a record takes an afternoon, we won't write them.
- Forces the rejected options to be written down, since that is the part
  of a decision that is hardest to reconstruct later.
- Plain text, so it diffs, greps, and renders on GitHub without tooling.
- Familiar to Mozilla engineers coming from other repositories.

## Considered Options

- [MADR][] 4.0.0 (Markdown Architectural Decision Records)
- [Michael Nygard's original template][nygard] (context, decision, consequences)
- A tool-managed log such as [log4brains][] or `adr-tools`
- No fixed structure

## Decision Outcome

Chosen option: "MADR 4.0.0", because it is the lightest format that still
has a "Considered Options" section. It is what [fxa][] uses, so the shape
is already familiar within Mozilla. And it is just Markdown: no generator,
no site, nothing to install.

Records are numbered `NNNN-short-title.md` from 0001, with the status kept
in YAML front matter. The template is [`template.md`](template.md) and the
process is in [docs/adr/README.md](README.md).

### Consequences

- Good, because a simple decision can be a short file: the maintained
  template marks most sections optional.
- Good, because the "Pros and Cons of the Options" section gives the
  rejected paths a permanent home.
- Neutral, because sequential numbers can collide between concurrent PRs.
  (fxa has two ADR 0028s for exactly this reason.) Checking open PRs before
  picking a number is enough at our size.
- Neutral, because YAML front matter is only rendered by some tools. On
  GitHub it shows as a small table, which is fine.

### Confirmation

The index in `docs/adr/README.md` lists every record. A PR that adds a file
to `docs/adr/` without an index row, or reuses a number, should be sent
back in review.

## Pros and Cons of the Options

### MADR 4.0.0

- Good, because "Considered Options" and "Pros and Cons" are built into the
  shape.
- Good, because of Mozilla precedent (fxa) and wide use elsewhere.
- Good, because it is actively maintained. 4.0.0 is the current release.
- Neutral, because the full template has more headings than most decisions
  need. The optional ones are marked and meant to be deleted.

### Nygard's template

- Good, because it is the shortest possible format: five headings.
- Bad, because it has no section for the options that were rejected. In
  practice that is the first thing a later reader wants to know.

### log4brains or adr-tools

- Good, because the tool numbers records, keeps the index, and (for
  log4brains) renders a browsable site.
- Bad, because it adds a Node or shell dependency for a handful of Markdown
  files. [Tecken][tecken] adopted log4brains in 2021 and its README still has
  the placeholder knowledge-base URL, which is roughly the failure mode to
  expect here too.

### No fixed structure

- Good, because there is nothing to learn.
- Bad, because without a prompt for "what else did you consider?", records
  tend to become justifications of a choice already made.

## More Information

The [MADR project][madr] publishes the template and its changelog. The
[adr.github.io][adr] site compares it with other templates.

[adr]: https://adr.github.io/
[fxa]: https://github.com/mozilla/fxa/tree/main/docs/adr
[log4brains]: https://github.com/thomvaill/log4brains
[madr]: https://adr.github.io/madr/
[nygard]: https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
[tecken]: https://github.com/mozilla-services/tecken/tree/main/docs/adr
