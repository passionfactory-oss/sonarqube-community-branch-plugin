# Upstream tracking

This repository is Passion Factory's internal fork of
[mc1arke/sonarqube-community-branch-plugin](https://github.com/mc1arke/sonarqube-community-branch-plugin).
This page records which upstream commit the fork is based on, what the fork changes, and how to
merge new upstream releases. Update it every time you sync.

## Upstream

- Repository: `https://github.com/mc1arke/sonarqube-community-branch-plugin.git`
- Upstream default branch: `master`
- Fork branch: `main`

## Sync status

- Last synced upstream commit: `be69d47` (2026-12-14, "Configure tests to use Mockito inline agent")
- Last upstream release included: `26.12.0` (SonarQube 26.12). `26.12.1` in upstream history is
  only the post-release version bump, not a release.
- Unmerged upstream PRs merged into the fork: none. Upstream now has its own versions of
  mc1arke/sonarqube-community-branch-plugin#1296, mc1arke/sonarqube-community-branch-plugin#1298,
  and mc1arke/sonarqube-community-branch-plugin#1302, which the fork had merged early. The sync at
  `be69d47` replaced the fork's copies with the upstream versions.
- Targeted SonarQube version: `26.12.0.136340` (webapp submodule at `sqcb-26.12.0`)
- Version on `main`: `27.1.0-SNAPSHOT`
- Last checked against upstream: 2026-12-24 (upstream `master` at `be69d47`)

## Fork-only changes

Keep this list current. During a sync these are the places where conflicts can appear.

- `README.md` — the two badges on the first lines point to this repository's SonarCloud project
  and `build.yml` on `main`, and a fork notice block sits directly below the introduction
  paragraph. Conflicts if upstream edits the badges or the lines around the introduction.
- `.github/workflows/integration-test.yml`, `scripts/integration-test.sh`,
  `scripts/integration-test/alm.sh` — upstream's end-to-end integration test with these fork
  modifications:
  - The script changes to the repository root first, so it runs from any directory.
  - The scanner containers join the Compose network (`<project>_sonarnet`) and reach SonarQube
    at `http://sonarqube:9000` (`SCANNER_SONARQUBE_URL`) instead of using `--network host`, which
    does not reach the host on Docker Desktop. This applies to `analyse` in the script and
    `fixture_analyse` in `alm.sh`.
  - A failed Compute Engine status request is retried until the deadline.
  - A failed `docker compose down` in the `EXIT` trap does not replace the test's exit status.
  - The workflow declares `permissions: contents: read` and a `concurrency` group that cancels
    superseded pull request runs, and its path filter also lists `settings.gradle` and
    `.dockerignore`.

  Conflicts if upstream edits the same lines; take the upstream version and re-apply these
  modifications.
- `.github/workflows/build.yml` — the `integration-test` job runs on pushes to `main` instead of
  upstream's `master`. Conflicts if upstream edits that job's condition; keep `main`.
- `.dockerignore` — also excludes `/sonarqube-lib/`, nested `node_modules/`, yarn caches, and the
  webapp build output, from the original head of
  mc1arke/sonarqube-community-branch-plugin#1298. Upstream did not keep these lines. Conflicts if
  upstream edits the file.
- `NOTICE` — fork copyright attribution. New file, so it does not conflict.
- `UPSTREAM.md` — this file. New file, so it does not conflict.
- `.gitignore` — `#Claude Code` and please plugin blocks after the IDE entries, before upstream's
  `#Local docker overrides` block. Conflicts if upstream edits the lines around them.
- `mise.toml`, `mise.macos-x64.toml`, `mise.lock`, `mise.macos-x64.lock`, `.miserc.toml` — tool
  versions (Zulu 21, Node 24, hk) and tasks. New files, so they do not conflict.
- `hk.pkl` — git hook configuration (`commit-msg` Conventional Commits check). New file, so it
  does not conflict.
- `.worktreeinclude`, `.claude/settings.json`, `.claude/agent-memory/` — worktree and Claude Code
  setup, and shared subagent memory. New files, so they do not conflict.
- `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` — community health files. New files, so
  they do not conflict.
- `ARCHITECTURE.md` — codebase map. New file, so it does not conflict; update it when an upstream
  sync changes the module structure.
- `CLAUDE.md`, `.please/`, `docs/` — Claude Code instructions and the please workspace (knowledge
  files, tracks, specs, ADRs). New files, so they do not conflict.
- `.gemini/config.yaml` — Gemini Code Assist PR review settings (draft PRs not reviewed). New
  file, so it does not conflict.

`LICENSE` is the verbatim LGPL-3.0 text from upstream. Do not edit it.

## Sync with upstream

1. Add the upstream remote, if it is not already configured:

   ```bash
   git remote add upstream https://github.com/mc1arke/sonarqube-community-branch-plugin.git
   ```

2. Fetch upstream and merge it into `main`. Merge instead of rebasing, because `main` is
   already pushed and rebasing would rewrite its history.

   ```bash
   git fetch upstream --tags
   git switch main
   git merge upstream/master
   ```

3. Resolve conflicts in the files listed in [Fork-only changes](#fork-only-changes).
4. Check out the `sonarqube-webapp` submodule at the commit the merge recorded:

   ```bash
   git submodule update --init --recursive
   ```

   If the fork targets a newer SonarQube than upstream, the merge keeps the fork's submodule
   commit. Do not move it back to upstream's older tag.

5. Update [Sync status](#sync-status) in this file, then push `main`.
