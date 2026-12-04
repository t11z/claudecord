---
title: Releasing
description: Versioning, tagging and what to check before cutting a release.
---

## Versioning

Semantic versioning driven by [Conventional Commits](https://www.conventionalcommits.org/):
`fix:` bumps the patch, `feat:` the minor, and a breaking change (`feat!:` or a
`BREAKING CHANGE:` footer) the major. Releases are cut by
[release-please](https://github.com/googleapis/release-please)
(`.github/workflows/release-please.yml`, `release-please-config.json`,
`.release-please-manifest.json`), which bumps the version in the root
`package.json`, the workspace packages and `package-lock.json` together and
prepends the release notes to `CHANGELOG.md`.

## Release checklist

1. `npm run lint && npm run typecheck && npm test && npm run build` — green.
2. **Real-token smoke test** (the one thing CI can't do):
   - start the bot (no Claude env var needed — there is no instance-wide one),
   - `/link-claude link` with a real `claude setup-token` token → verified and stored,
   - mention it → thread is created, answer streams in,
   - reply in the thread → context is remembered (resume works),
   - `/reset`, `/usage`, `/help` respond,
   - dashboard loads, sessions table shows the thread, Claude subscriptions
     card shows the linked user.
3. `docker build .` succeeds and the container starts in setup mode without
   env vars.
4. release-please keeps a release PR (`chore(main): release X.Y.Z`) open on
   `main` and updates it with every merged change. Review its version bump and
   `CHANGELOG.md` entry.
5. The release PR is opened with `GITHUB_TOKEN`, so its CI run (started by the
   release-please workflow) does not count as a PR check. Close and reopen the
   PR to get a counting CI run, wait for it to pass, then merge it. If
   release-please updates the PR afterwards, close and reopen it again.
6. The merge creates the `vX.Y.Z` tag and the GitHub release, and the
   release-please workflow then runs the image build (see below). Do not push
   tags by hand for a normal release.

The repository setting *Settings → Actions → General → Allow GitHub Actions to
create and approve pull requests* must be enabled, or release-please cannot
open its PR.

## Docs deployment

The docs site auto-deploys to GitHub Pages via `.github/workflows/docs.yml`
on every push to `main` touching `docs/**`. There is no versioned docs
snapshot — docs describe `main`. Call out not-yet-released behavior with a
Starlight `:::note` when necessary.

## Docker image publishing

Merging the release PR runs `.github/workflows/release.yml` for the new tag
(the release-please workflow calls it, because a tag created with
`GITHUB_TOKEN` does not trigger tag-push workflows). Pushing a tag matching
`v*.*.*` by hand (optionally with a `-rc.1`-style suffix) still triggers it
too. It builds a **multi-arch image
(`linux/amd64` + `linux/arm64`)** via Buildx/QEMU and pushes it to
[GHCR](https://github.com/t11z/claudecord/pkgs/container/claudecord)
as `ghcr.io/t11z/claudecord`.

Tags produced from `v1.2.3`:

| Tag | When |
| --- | --- |
| `1.2.3` | always |
| `1.2` | always |
| `1` | stable releases only (no `-` suffix) |
| `latest` | stable releases only |

Pre-releases (e.g. `v1.2.3-rc.1`) are published under their exact version tag
only — they never move `latest`. Since the workflow also accepts
`workflow_dispatch`, you can trigger a one-off build from any commit (with an
optional extra image tag, input `extra_tag`) without cutting a real release — handy for testing the
Dockerfile itself.
