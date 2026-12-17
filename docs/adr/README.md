# Architecture decision records

This directory is the decision log for the add-ons repositories as a group.
Each file records one decision that was hard to make, is expensive to reverse,
or is likely to be questioned later. The point is that in a year, when someone
asks "why on earth do we do it like this?", the answer is a file in a repository
rather than a memory in someone's head (or, worse, nobody's head).

Why we keep them, with the sources behind the practice, is [ADR
0001](0001-use-architecture-decision-records.md). The format is [MADR][] 4.0.0,
the same one used by [fxa][] and other Mozilla projects; that choice is [ADR
0002](0002-use-madr-format.md).

```{toctree}
:hidden:
:glob:

0*
```

## Index

| ADR                                               | Title                             | Status   |
| ------------------------------------------------- | --------------------------------- | -------- |
| [0001](0001-use-architecture-decision-records.md) | Use architecture decision records | accepted |
| [0002](0002-use-madr-format.md)                   | Use the MADR format               | accepted |
| [0003](0003-name-the-default-branch-main.md)      | Name the default branch `main`    | accepted |
| [0004](0004-use-github-actions-for-ci.md)         | Use GitHub Actions for CI         | accepted |
| [0005](0005-use-trusted-publishing-for-npm.md)    | Use trusted publishing for npm    | accepted |
| [0006](0006-use-fluent-for-pinguino-l10n.md)      | Use fluent for new devhub l10n    | accepted |

## When to write one

Write an ADR when a decision meets at least one of these:

- It is hard to undo (a hosting platform, a deploy model, a wire format).
- You considered more than one option and the choice was not obvious.
- A reviewer, or a future you, could reasonably ask "why not X?".
- It changes something that other systems or teams depend on.

Don't write one for things that are trivially reversible, or that are explained
well enough in a commit message. A handful of honest records beats fifty thin
ones.

Rejected ideas count. If we spent a day evaluating something and said no, the
"no" is worth recording so nobody repeats the day.

## How to write one

1. Copy [`template.md`](template.md) to `NNNN-short-title.md`, where `NNNN`
   is the next free four-digit number and the title is kebab-case. Check the
   index _and_ open pull requests for the number: two ADRs opened at the same
   time will collide, and the second to land has to renumber.
2. Fill in the sections. Delete the optional ones you don't need; the
   template says which are which. People (`decision-makers`, `consulted`,
   `informed`) are GitHub usernames, so they stay resolvable after names
   and teams change. Keep it short. A page is typical; two is long.
3. Set `status: accepted`, add a row to the index above, and open a pull
   request. The PR is where the discussion happens, so the record itself
   only needs the outcome and the reasoning, not the whole debate. If the
   discussion changes the decision, edit the record in the PR.
4. Merging is acceptance. Nothing on `main` is undecided, so there is no
   status to flip afterwards.

Use `status: proposed` only for a decision that is agreed in principle but
not yet in effect, such as one waiting on a budget or another team. Flip it
to `accepted` in a follow-up PR when it takes effect.

## Statuses

| Status       | Meaning                                                        |
| ------------ | -------------------------------------------------------------- |
| `proposed`   | Agreed in principle, not yet in effect. Rare; see above.       |
| `accepted`   | In effect. This is what we do, or should do.                   |
| `rejected`   | Considered and turned down. Kept so the reasoning isn't lost.  |
| `deprecated` | No longer applies, and nothing replaces it.                    |
| `superseded` | Replaced by a later ADR. Write it as `superseded by ADR-NNNN`. |

## Changing your mind

An accepted ADR is not edited, except to change its status. If the decision no
longer holds, write a new ADR that says what changed and why, mark the old one
`superseded by ADR-NNNN`, and link the two in both directions. Numbers are never
reused.

The reason for the immutability is the same as for git history: a decision log
you can rewrite is a decision log you can't trust. Typo fixes and broken links
are fine.

[fxa]: https://github.com/mozilla/fxa/tree/main/docs/adr
[madr]: https://adr.github.io/madr/
