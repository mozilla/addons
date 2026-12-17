---
status: accepted
date: 2026-12-17
decision-makers: diox, benjamin, eviljeff  # plus meeting attendees: Alan, Will, Luca, Christina, Dave, Shane
consulted: 
informed:
---

# Use Fluent for localization of the Pinguino (Developer Hub) frontend

## Context and Problem Statement

Pinguino, the rebuilt Developer Hub frontend (built with Lit), needs localizable strings ([AMOENG-2874](https://mozilla-hub.atlassian.net/browse/AMOENG-2874) and [AMOENG-2874](https://mozilla-hub.atlassian.net/browse/AMOENG-3084)). AMO's existing Django code uses gettext/`.po` files synced through Pontoon, but Pinguino has no localization format yet. Which format and workflow should it use?

The investigation is in [AMOENG-3084](https://mozilla-hub.atlassian.net/browse/AMOENG-3084), including a working prototype that renders translated strings under both `/en-US/` and `/fr/`. The team discussed it on 2026-12-17 and agreed to use Fluent, with this ADR to record the pros and cons.

## Decision Drivers

* Pontoon (the Mozilla l10n team's tool) must be able to pick up source strings and write translations back, with no special project settings.
* Fit with what Mozilla and Firefox have standardized on, and with other Mozilla web projects using Lit.
* Fit with the existing build, which bundles the frontend into assets, and with the `addons-server-l10n` locale sync.
* Maintenance cost of tooling, and developer ergonomics.
* Long-term viability: avoid adopting a "new hotness" that is later dropped and leaves us maintaining it.
* Reuse of existing Mozilla logic and libraries, such as `@fluent/dom`, rather than custom code.

## Considered Options

* Fluent (`.ftl`)
* gettext (`.po`)
* XLIFF, via `@lit/localize` and `@lit/localize-tools`

## Decision Outcome

Chosen option: "Fluent (`.ftl`)", because it is the format Mozilla and Firefox have standardized on, Pontoon supports it without extra configuration, and other Mozilla and MDN projects already use it, including with Lit. The prototype also showed it works with our build, with only light runtime code.

The main concern raised was that Fluent could be dropped in future, leaving us to maintain it. The team judged that unlikely: it is a maintained project, and Firefox, FxA, MDN, the enterprise console and new tab all use it.

Pinguino's string structure will follow how other Fluent consumers organize theirs, not the structure AMO uses for gettext. Since we are migrating format anyway, we migrate structure too.

### Consequences

* Good, because Pinguino uses the same localization standard as the rest of Mozilla, so the l10n team and localizers already know it.
* Good, because no extraction or compile step is needed in source: `.ftl` files are plain text, read and parsed at runtime. The prototype's `l10n.ts` is lightweight.
* Good, because the build already compiles all locales into JS assets, so this should work with the current process.
* Bad, because strings are keyed by identifier, not by English text. Developers must add each identifier to the default en-US `.ftl` file by hand, with comments (for example, describing variables).
* Bad, because AMO then maintains two formats: gettext for Django, Fluent for Pinguino.
* Good, because other Mozilla web frontends (FxA, enterprise console, new tab) use [`@fluent/dom`](https://github.com/projectfluent/fluent.js/tree/main/fluent-dom), so we may be able to reuse existing logic. Laura from the FxA team has offered help and advice.
* Neutral, because the implemention didn't follow the style of any other project. Follow-up: decide whether to move closer to a standard implementation, for example by adopting `@fluent/dom`.
* Neutral, because the [Firefox Fluent guidelines](https://source.firefox.dev/docs/l10n/fluent/review.html#changes-to-existing-messages) require a new string ID when a message changes. That is a Firefox process rule, not a Fluent requirement, and the guidelines cover client-installed software, not web apps. We should decide separately whether to adopt the rule.

### Confirmation

* Pontoon picks up the base en-US `.ftl` file and writes translations back under the locale directory.
* Pinguino is built **after** the locale sync from `addons-server-l10n`, so all locales are compiled into the assets on dev, stage and prod.

## Pros and Cons of the Options

### Fluent (`.ftl`)

* Good, because it is Mozilla and Firefox's standard, and the l10n team confirmed no special Pontoon settings are needed.
* Good, because it is maintained, and Firefox itself uses it.
* Good, because it is already used with Lit by [MDN](https://github.com/mdn/fred/tree/main/l10n) and the [enterprise console](https://github.com/mozilla/enterprise-console/tree/main/apps/frontend), and by [FxA](https://github.com/mozilla/fxa) (without Lit).
* Good, because it needs no extraction or compilation tooling.
* Bad, because of the identifier-keyed workflow and manual en-US maintenance described above.

### gettext (`.po`)

Not prototyped. It would reuse the tooling the AMO frontend already uses.

* Good, because we already understand and maintain that toolchain.
* Bad, because it commits us to a less modern standard for the foreseeable future.

### XLIFF (`@lit/localize`)

* Good, because Lit supports it natively, and Pontoon supports the format.
* Bad, because it is XML, which is awkward to work with.
* Bad, because it is neither what AMO uses today (`.po`) nor what Mozilla has standardized on (Fluent).

## More Information

* Prototype: <https://github.com/eviljeff/olympia/tree/amoeng-3084-localizable-strings-investigation>. Locale files live in the `addons-server-l10n` checkout and are not part of the patch. To try it, add `locale/fr/pinguino/devhub.ftl` with an `activity-feed-heading` entry.
* File layout:
  * The base en-US `.ftl` file lives in `addons-server` under `src/pinguino/devhub`. The default text is in a file, not in code, and the build copies it into the locales git repo.
  * Any `.ftl` under `/templates/xxx/` is treated as a base localization, with output under `/yy-YY/xxx/`.
  * For local development, the localizations directory is symlinked into the Pinguino container. The symlink can go if the container is flattened.
* Build: locales are compiled at build time, but in real time in local development.
* Revisit if Fluent loses maintenance or Pontoon support, or if the `@fluent/dom` follow-up shows our custom approach cannot be reconciled with the standard one.
* Related ADRs: none.
