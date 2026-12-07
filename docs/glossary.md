# Glossary

Terms you will run into in these docs, in the release notes and in the add-ons
repositories. Each entry says what the term means here, and links to the page
that covers it in more detail where there is one.

To link to an entry from another Markdown page, write ``{term}`AMO` ``.

## Products and concepts

```{glossary}
Add-on
  Software that changes or extends Firefox. Extensions and themes are both
  add-ons.

Add-ons Manager
  The part of the browser that installs, runs and updates add-ons. It also
  provides pages such as `about:addons`. Its code is in `mozilla-central`
  and its bugs are in {term}`Bugzilla` (product: Toolkit, component: Add-ons
  Manager). See [Repositories](./repositories.rst).

Admin Tools
  The part of `addons-server` that staff use to administer {term}`AMO`.

AMO
  [addons.mozilla.org](https://addons.mozilla.org), the website where people find and install add-ons and
  where developers publish them.

Developer Hub
  The part of `addons-server` where add-on developers submit and manage
  their add-ons.

e10s
  Short for Electrolysis, the project that made Firefox run in more than one
  process. {term}`WebExtensions` were designed to work with it.

Extension Workshop
  The site that teaches people how to build, publish and manage Firefox
  extensions. Its repository is `extension-workshop`.

FxA
  Firefox Accounts, the Mozilla login system that replaced AMO's own accounts.
  See the [migration UX specs](./ux/fxa-migration.rst).

MDN
  MDN Web Docs (developer.mozilla.org), where the documentation for
  {term}`WebExtensions` lives.

Reviewer Tools
  The part of `addons-server` that reviewers use to review submitted
  add-ons.

WebExtensions
  The API for building Firefox extensions. It is largely compatible with the
  extension API in Google Chrome. Its code is in `mozilla-central` and
  its bugs are in {term}`Bugzilla` (product: Toolkit, component:
  WebExtensions).
```

## Repositories

Each repository is described on the [Repositories](./repositories.rst) page.
The entries below are names that page does not explain.

```{glossary}
blog-utils
  A package in the `addons-frontend` repository that is published to npm.
  It is tagged by hand, with tags of the form `blog-utils-{semver}`. See
  [Tag Services](./push_duty/tag-services.md).

olympia
  An old name for `addons-server`. It still appears in some places, such
  as the `olympia-prod` project in {term}`Sentry`. Before that, the project was
  called *zamboni*, and before that *remora*.
```

## Environments

```{glossary}
allizom
  "mozilla" spelled backwards. The `allizom.org` domain hosts the {term}`dev`
  and {term}`stage` sites.

dev
  The first environment code reaches, at `addons-dev.allizom.org`. Merging a
  pull request to the default branch deploys it to dev. Also written `-dev`.

prod
  Production: `addons.mozilla.org`.

stage
  The pre-production environment, at `addons.allizom.org`. A release is
  deployed here first so that {term}`QA` can check it before it goes to
  {term}`prod`.
```

## Releasing

See [Push Duty](./push_duty/index.md) for the whole process.

```{glossary}
ArgoCD
  The tool used to deploy to {term}`prod`. See
  [Releasing AMO](./push_duty/release-docs.md).

Cherry-pick
  A way to ship a change outside the regular schedule. You copy chosen commits
  from the default branch onto the tag you want to replace, then push a new
  tag with `-1`, `-2` and so on appended, for example `2026.05.28-1`. See
  [Cherry picking](./push_duty/cherry-picking.md).

Draft release
  A GitHub release that has been created but not published. One is created at
  the end of each {term}`push` and collects notes for the next one. Publishing
  it creates the {term}`tag` and starts a deploy to {term}`stage`. See
  [Releasing AMO](./push_duty/release-docs.md).

Push
  A deploy of {term}`AMO` to {term}`prod`. The release goes to {term}`stage`
  first, then to prod.

Push duty
  The job of running a {term}`push`. It rotates between developers with each
  push.

Push hero
  The developer on {term}`push duty` for the current push.

QA
  Quality assurance. QA checks {term}`stage` for defects before a
  {term}`push`, and does a sanity check of {term}`prod` after it.

Release document
  The notes for one {term}`push`: what is shipping, blockers, cherry-picks and
  tasks to do before and after the deploy. There are GitHub
  releases on `addons-server` and `addons-frontend`, as well as
  the scanners.

Security advisory
  A private GitHub advisory, opened as a draft for a security bug reported in
  {term}`Bugzilla`. It is never published. It exists so that the fix can be
  worked on in a private fork and pull request. See
  [Security fixes](./push_duty/security-fixes.md).

Tag
  The git tag that names a release. Tags have the form `YYYY.MM.DD`, where the
  date is the date of the {term}`push`, not the date of tagging. See
  [Tag Services](./push_duty/tag-services.md).

upstream
  The git remote that points at the Mozilla repository, as opposed to `origin`,
  which points at your own fork.
```

## Monitoring and bug tracking

```{glossary}
Bugzilla
  Mozilla's bug tracker, at [bugzilla.mozilla.org](https://bugzilla.mozilla.org). Browser bugs and all security
  bugs are filed there. Most other add-ons bugs are GitHub issues.

Grafana
  Dashboards for site performance and health, checked during and after a
  {term}`push`. See [Monitoring](./push_duty/monitoring.md).

Sentry
  The error tracker, checked for new errors during and after a {term}`push`.
  See [Monitoring](./push_duty/monitoring.md).
```

## Localization

See [Localization](./l10n.rst).

```{glossary}
dbr
  The two debug locales, generated from the English strings: `dbl` reads left
  to right and `dbr` reads right to left. Use them to find strings that are not
  marked for extraction, by replacing the locale in a URL (`/en-US/` becomes
  `/dbr/`).

l10n
  Localization: "l", ten letters, "n".

Pontoon
  Mozilla's translation platform, at pontoon.mozilla.org. Both
  `addons-server` and `addons-frontend` are translated there.

potools
  The tool that builds the debug locales. See {term}`dbr`.

String extraction
  Collecting newly added text from the code so that it can be translated in
  {term}`Pontoon`.
```

## Build and CI

```{glossary}
GAR
  Google Artifact Registry, where Docker images are stored. The `login-gar`
  action in this repository logs a workflow in to it.

SBOM
  Software bill of materials: a list of everything a piece of software is
  built from. A workflow in this repository generates one for each release.
```
