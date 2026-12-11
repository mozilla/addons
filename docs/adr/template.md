---
# Only `status` and `date` are required. Delete the others if they add nothing.
status: "{proposed | accepted | rejected | deprecated | superseded by ADR-NNNN}"
date: {YYYY-MM-DD, when the status last changed}
# People are GitHub usernames, comma-separated, without the leading @.
decision-makers: {who made the call}
consulted: {whose opinion you asked for, if anyone}
informed: {who needs to know, if anyone}
---

# {Short title: the problem and the chosen solution}

## Context and Problem Statement

{Two or three sentences on the situation and the problem. Phrasing it as a
question often helps: "How should we deploy this service?" Link the
issue or discussion if there is one. Say what is in scope and what isn't.}

<!-- Optional. Delete if not needed. -->
## Decision Drivers

* {a constraint, a quality we care about, a force pushing one way}
* {another one}

## Considered Options

* {option 1}
* {option 2}
* {option 3}

## Decision Outcome

Chosen option: "{option 1}", because {the reason in one or two sentences:
it was the only one meeting a hard constraint, it best balanced the drivers,
and so on}.

<!-- Optional. Delete if not needed. -->
### Consequences

* Good, because {something gets better}
* Bad, because {something gets worse, or we take on a risk}

<!-- Optional. Delete if not needed. -->
### Confirmation

{How we will know the decision was followed. A test, a CI check, a review
checklist item, or "by inspection" is all fine.}

<!-- Optional, but useful when the options were close. Delete if not needed. -->
## Pros and Cons of the Options

### {option 1}

* Good, because {argument}
* Neutral, because {argument}
* Bad, because {argument}

### {option 2}

* Good, because {argument}
* Bad, because {argument}

<!-- Optional. Delete if not needed. -->
## More Information

{Anything else: links, evidence, when to revisit this, which ADR this
supersedes or is superseded by.}
