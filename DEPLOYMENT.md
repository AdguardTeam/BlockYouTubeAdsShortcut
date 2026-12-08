# Deployment

- [Overview](#overview)
- [Deployment Model](#deployment-model)
- [CI Pipelines](#ci-pipelines)
    - [CI (`ci.yml`)](#ci-ciyml)
    - [Mirror (`mirror.yml`)](#mirror-mirroryml)
    - [Prepare Release (`prepare-release.yml`)](#prepare-release-prepare-releaseyml)
    - [Publish Release (`publish-release.yml`)](#publish-release-publish-releaseyml)
    - [Cleanup Merged Branch (`cleanup-merged-branch.yml`)](#cleanup-merged-branch-cleanup-merged-branchyml)
- [Build Artifacts](#build-artifacts)
- [Release Process](#release-process)
- [Distribution](#distribution)
    - [GitHub Releases](#github-releases)
    - [iOS Shortcuts (iCloud)](#ios-shortcuts-icloud)
    - [iCloud Shared Link Regeneration](#icloud-shared-link-regeneration)
- [External Integrations](#external-integrations)
- [Infrastructure Dependencies](#infrastructure-dependencies)
- [Environment Variables](#environment-variables)
- [Error Reporting](#error-reporting)
- [Logging](#logging)

## Overview

Block YouTube Ads Shortcut is a client-side JavaScript userscript distributed to
end users via iOS Shortcuts — there is no server, database, or cache to deploy.
"Deployment" for this project means: building the four self-contained artifacts,
mirroring the repository to the public mirror
(`AdguardTeam/BlockYouTubeAdsShortcut`), publishing a GitHub Release with the
built artifacts, and distributing iCloud shortcut links that point to the
released code.

This document covers the CI/CD pipelines, release process, distribution
channels, external integrations, and the iCloud shared link regeneration
procedure. See `AGENTS.md` for build commands and development setup, and
`README.md` for end-user installation instructions.

## Deployment Model

There is no runtime server. The code is built once per release and served as
static files from GitHub Releases. End-user devices fetch the latest `index.js`
at runtime (remote variant) or run a snapshot bundled into the shortcut
(standard variant).

```text
Source repo (private)
    │
    ├── ci.yml ──────── Lint + build on PR / push to master
    │
    ├── mirror.yml ───── Push source → AdguardTeam/BlockYouTubeAdsShortcut
    │                    (branches/notes on every push)
    │
    ├── prepare-release.yml ── Open release-bump PR (manual trigger)
    │
    ├── cleanup-merged-branch.yml ── Delete merged PR head branches (keep-list)
    │
    └── publish-release.yml ── Tag → build → private release; tag push + public release (approval)
                               on public mirror + Slack notification
                                     │
                                     ├── index.js ── served as release asset
                                     │              (fetched by remote.js at runtime)
                                     │
                                     └── iCloud shortcuts (agrd.io short links)
                                          point users to the shortcut installer
```

## CI Pipelines

All pipelines run on the self-hosted `team-extensions` runner
(Kubernetes-based). See `AGENTS.md` for the Docker base image and build tooling.

### CI (`ci.yml`)

- **Trigger**: pull request, push to `master`.
- **Runner**: `team-extensions`.
- **Steps**: checkout → Docker build targeting `test-output` → verify all four
  artifacts exist → upload each as a workflow artifact.
- **Purpose**: gate merges — lint, build, and artifact presence must pass.

### Mirror (`mirror.yml`)

- **Trigger**: push to `master`.
- **Runner**: reusable workflow
  `AdGuardSoftwareLimited/actions/.github/workflows/mirror.yml@master`.
- **Target**: `git@github.com:AdguardTeam/BlockYouTubeAdsShortcut.git`.
- **Permissions**: `contents: read`, `actions: write` (disable mirror
  workflows), `id-token: write` (Octopass token).
- **Purpose**: keep the public mirror in sync with the private source repo on
  every merge to `master`. The workflow pushes branches and notes only; the
  release tag reaches the public mirror solely through the post-approval
  `mirror` job in `publish-release.yml`.

### Prepare Release (`prepare-release.yml`)

- **Trigger**: `workflow_dispatch` with a `tag` input.
- **Runner**: reusable workflow
  `AdGuardSoftwareLimited/actions/.github/workflows/create-release-pr.yml@master`.
- **Input**: `tag` — release tag with `v` prefix. A `-beta` suffix
  (e.g., `v1.2.0-beta.1`) creates a prerelease; no suffix (e.g., `v1.2.0`)
  creates a stable release.
- **Permissions**: `contents: write`, `id-token: write`.
- **Purpose**: open a release-bump PR that finalizes `CHANGELOG.md`. When
  merged, `publish-release.yml` takes over.
- **Run name**: a manual run shows the requested tag in the Actions run
  list, for example, `Prepare release v1.2.0`.

### Publish Release (`publish-release.yml`)

- **Trigger**: pull request closed on `master`, or `workflow_dispatch`.
- **Jobs**:
    1. **tag** — `tag-from-changelog.yml` reusable workflow; parses the version
       and changelog from `CHANGELOG.md` and creates the git tag.
    2. **build** — injects the release version into `package.json`, runs
       `test-output` (lint + build) and `build-output` (release artifacts),
       uploads them as the `release-files` artifact.
    3. **gh-release** — `create-gh-release.yml` reusable workflow; creates the
       GitHub Release of record in this repository with the built artifacts.
       Prerelease flag is set for `-beta` tags.
    4. **approve-release** — bound to the `github-release` environment; the
       run pauses here until an extensions-team reviewer approves the
       deployment. It waits for `gh-release`, so the private release of record
       (with its tag) already exists; the `master` branch was mirrored on the
       merge. Only the push of the tag to the public mirror and the public
       release wait for this approval.
    5. **mirror** — `mirror.yml` reusable workflow; pushes this release's tag
       to the public mirror after the approval. Branches and notes are mirrored
       by the standalone `mirror.yml` on a merge; on `workflow_dispatch` they
       are not re-synced here, only the tag is published.
    6. **release-public** — `create-gh-release.yml` reusable workflow; creates
       the GitHub Release on the public mirror.
    7. **notify** — Slack notification to `#adguard-extension-vcs`. It runs
       when `tag` was not skipped: successful releases are reported with the
       release URL; a failed `tag`, `build`, `approve-release`, `gh-release`,
       `mirror`, or `release-public` is reported with its result, while a
       cancelled run or an unmerged PR close stays silent.
- **Permissions**: `contents: write` (tag, gh-release, release-public),
  `contents: read` + `actions: write` (mirror; the reusable workflow declares
  both), `id-token: write` (gh-release, mirror, release-public, notify).

### Cleanup Merged Branch (`cleanup-merged-branch.yml`)

- **Trigger**: `pull_request: [closed]`; the callee deletes only merged heads.
- **Callee**: `AdGuardSoftwareLimited/ext-shared-actions/.github/workflows/delete-merged-branch.yml@master`.
- **Permissions**: workflow-level `contents: read`, job-level `contents: write`.
- **Behavior**: deletes the merged PR head branch unless it matches the callee
  default keep-list `(release|hotfix|master$)`, skips fork heads, and refuses to
  delete a branch that moved past the merged head. `delete_branch_on_merge`
  stays `false`.

## Build Artifacts

The Docker build (`Dockerfile`) produces four self-contained files in `dist/`:

| File | Purpose |
| --- | --- |
| `block-youtube-ads.user.js` | Userscript with metadata header (for userscript managers) |
| `extension.js` | Browser-extension variant (`ExtensionJavaScriptClass`) |
| `index.js` | iOS Shortcut variant; served as a GitHub Release asset |
| `remote.js` | Remote loader; fetches `index.js` at runtime and `eval()`s it |

The CI pipeline uses the `test-output` target (lint + build); the release
pipeline additionally uses the `build-output` target for the release artifacts.

## Release Process

The `github-release` environment is provisioned by `terraform-github`
(`team_extensions.tf`) with required reviewers from the extensions team and
`prevent_self_review`, so the approval gate is active.

1. **Prepare** — trigger `prepare-release.yml` with the target tag
   (e.g., `v1.2.0`). This opens a PR finalizing `CHANGELOG.md`.
2. **Review and merge** — the release-bump PR is reviewed and merged to
   `master`.
3. **Publish** — `publish-release.yml` fires on PR close:
    - Tags the release commit (version parsed from `CHANGELOG.md`).
    - Builds and uploads the four artifacts.
    - Creates the GitHub Release of record in this repository.
    - Waits for an extensions-team approval on the `github-release`
      environment, then mirrors to the public mirror and creates the public
      GitHub Release.
    - Posts a Slack notification to `#adguard-extension-vcs`.
4. **Verify** — confirm both GitHub Releases (this repository and
   `AdguardTeam/BlockYouTubeAdsShortcut`) include all four artifacts and that
   `https://github.com/AdguardTeam/BlockYouTubeAdsShortcut/releases/latest/download/index.js`
   serves the new `index.js`. Releases are forward-only: the private release
   appeared with the first release after the change; older versions are not
   backfilled.

## Distribution

### GitHub Releases

This repository and the public mirror `AdguardTeam/BlockYouTubeAdsShortcut`
each host a GitHub Release with the four built artifacts. The private release
is the team's release of record; the public release is created only after an
extensions-team approval of the `github-release` environment. The `remote.js`
loader fetches the latest `index.js` from:

```text
https://github.com/AdguardTeam/BlockYouTubeAdsShortcut/releases/latest/download/index.js
```

This URL always resolves to the most recent stable (non-prerelease) release.
Users running the remote shortcut variant receive updates automatically on
each launch — no reinstall required.

### iOS Shortcuts (iCloud)

End users install the shortcut via iCloud shared links distributed through
`agrd.io` short links:

- **Standard version**: `https://agrd.io/ios_youtube_shortcut` — bundles a
  snapshot of `index.js` at install time. Users must reinstall to receive
  updates.
- **Remote version**: `https://agrd.io/ios_youtube_shortcut_remote` — bundles
  `remote.js`, which fetches the latest `index.js` from GitHub Releases on
  every launch. Users receive updates automatically.

The `agrd.io` short links redirect to iCloud shared shortcut links managed by
the Mobile/Extensions team. These links are external to this repository.

### iCloud Shared Link Regeneration

> When the `remote.js` fetch URL is changed (e.g., from
> `raw.githubusercontent.com/.../master/dist/index.js` to
> `releases/latest/download/index.js`), the iCloud shortcut's shared link
> (currently `https://agrd.io/ios_youtube_shortcut_remote`) **must be
> regenerated** and re-shared. iOS Shortcuts embed the fetch URL at creation
> time — existing installations fetch the old URL until users re-install the
> shortcut. Coordinate the iCloud link re-share and the `agrd.io` redirect
> update with the Mobile/Extensions team before merging URL changes.

**General rule**: Any change to the URL in `src/remote.js` requires
regenerating the iCloud shared link for the remote shortcut and updating the
corresponding `agrd.io` redirect. Without regeneration, existing installations
continue fetching from the old URL indefinitely.

## External Integrations

| Integration | Purpose |
| --- | --- |
| `AdGuardSoftwareLimited/actions` reusable workflows | `mirror.yml`, `create-gh-release.yml`, `create-release-pr.yml`, `tag-from-changelog.yml` |
| `AdGuardSoftwareLimited/ext-shared-actions` reusable workflows | `delete-merged-branch.yml` (branch cleanup on merged PRs) |
| Octopass (OIDC token) | Authenticate pushes to the public mirror repo `AdguardTeam/BlockYouTubeAdsShortcut` |
| Slack (`#adguard-extension-vcs`) | Release success/failure notifications via `actions/slack@master` |
| iCloud shortcuts (via `agrd.io`) | End-user distribution of the standard and remote shortcut variants |
| GitHub Releases | Hosting the four built artifacts; `remote.js` fetches `index.js` from the latest release |

No API keys or secrets are stored in this repository. The Octopass OIDC token
and any other credentials are provided at runtime via GitHub Actions secrets
(`secrets: inherit`) and are managed by the Infra team.

## Infrastructure Dependencies

None. This project has no database, cache, message queue, or object storage.
The only runtime dependency is the end-user's device fetching `index.js` from
GitHub Releases (remote variant).

## Environment Variables

None. There are no environment variables in the application code. The release
version is injected into `package.json` at build time by the
`publish-release.yml` workflow (sourced from `CHANGELOG.md` via the tag job),
not from an environment variable.

## Error Reporting

None. There is no Sentry, Bugsnag, or other error reporting integration. Entry
points catch exceptions and route them to the Shortcuts `completion()` API;
outside the Shortcuts runtime, `completion` is polyfilled to `console.log`.

## Logging

Minimal. The script uses `console.log` for diagnostics within the sandboxed
Shortcuts runtime. Logs are not persisted or shipped to an external service —
they appear only in the iOS Shortcuts debug console (if enabled). No logging
framework or log-level configuration exists.
