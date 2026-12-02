# AGENTS.md

Guidance for coding agents working in this repository.

## What this is

The organization's community health files, which GitHub serves to every
repository in `kanso-labs` that carries no copy of its own, plus the canonical
conventions the repositories restate, the shared Renovate preset they extend,
and the workflow that redeploys kansolabs.org when a guideline changes.

**[`README.md`](README.md) is the reference, and this file does not repeat it.**
It lists which paths GitHub serves and which it does not, the three rules that
govern editing anything here, and why `CONVENTIONS.md` and `LICENSE.md` live in
a repository that serves neither. Read it before changing a file.

Duplicating it here would create exactly the drift this repository exists to
remove: two descriptions of one contract, diverging the first time only one of
them is updated.

## What is different about working here

**A change here reaches every repository immediately.** There is no release, no
tag and no pin: GitHub reads these files from `main`. So a half-finished edit to
`CODE_OF_CONDUCT.md` is live the moment it is pushed, in every repository that
carries no copy of its own, all at once.

`renovate-config.json` is the same, by a different route. Renovate resolves
`local>kanso-labs/.github:renovate-config` from `main` on every run, so a change
to the shared preset reaches every managed repository within three hours — and a
malformed one does not fail loudly, it errors each repository's config
resolution.

There is no CI here to catch that. `kanso-labs/renovate` is the only repository
that runs Renovate in CI, through its `Dry run Renovate` job, so a preset change
is worth checking against a branch there before merging it here.

**Four of the guidelines are also pages on kansolabs.org**, and a push to `main`
that touches one redeploys the site through `Rebuild home page`. So a change to
`CONTRIBUTING.md`, `SUPPORT.md`, `SECURITY.md` or `CODE_OF_CONDUCT.md` is public
there within minutes too, and a file that does not open with a `#` heading fails
the site's build. README.md's "kansolabs.org renders four of these files" says
how it fits together.

**The profile's logo is a copy of the brand files in kanso-labs/design.**
`profile/kanso-labs-horizontal.svg` and its `-reversed` twin are the brand's
`logo/svg/` masters, which kanso-labs/design builds from its `brand/` folder into
`public/brand/logo/svg/`, copied unmodified, and `profile/README.md` loads them
from raw.githubusercontent.com so the page depends on no brand site's paths.
When the brand changes, copy its new files over them rather than editing them. The
organization's avatar and the repositories' social previews are the brand's
too, but they are uploaded in GitHub's settings, not kept here.

**`PROJECTS.md` has a second copy that is not a file.** The Default Project
Template, in the organization's GitHub Projects, implements it: its fields,
views and workflows are the ones the file lists, and every new project is
copied from it. A change to the standard is a change here and one to the
template, and the template's settings are edited on GitHub rather than in a
pull request.

**Nothing formats or lints this repository.** There is no `package.json`, no
Prettier and no oxfmt — the same arrangement as `renovate`. Match the
surrounding style by hand: prose wrapped at 80 columns, tables left to run past
it.

**`CONVENTIONS.md` is copied into every other repository's `AGENTS.md`, by
hand.** A change to it is a pull request here and one per copy, and nothing
fails if you only make one. That is stated in the file itself, under "Keeping
the copies in step", which also says how to find the copies, and it is the one
thing here most likely to go quietly wrong.

## Commands

**Dependabot raises security updates here and nothing else.**
`.github/dependabot.yaml` has one `github-actions` entry with
`open-pull-requests-limit: 0` and `commit-message.prefix: deps`, so a security
update is titled like Renovate's dependency pull requests, although Renovate
types its own action updates `ci` everywhere but `kanso-labs/actions`. Nothing
releases here either way. `dependabot-auto-merge.yaml`
enables squash auto-merge for its minor and patch updates. The ruleset requires
no status checks, so such a pull request merges as soon as GitHub allows.

There is nothing to build, test or format. One command redeploys kansolabs.org
without a change here, through the same workflow a push starts:

```shell
gh workflow run rebuild-home-page.yaml --repo kanso-labs/.github
```
