# qBittorrent-nox Static Builds — maintainer handoff

## 1. Scope and base

2026-12-21 UTC · [Draft PR #1](https://github.com/pirat820/qbittorrent-nox-static/pull/1) · `docs/b-plus-standardization-20261206` → `master`.
- verified_base_sha: `83e656d0f8282a3beccde6594df73f863323945d`
- verified_evidence_sha: `ef35eefbd637e15ffc4f953f5d8e49f037553ab5` (prior documentation candidate). Read the current head from the PR and compare with `git rev-parse HEAD`.

## 2. Evidence

VERIFIED_GITHUB — **PUBLIC** fork with Issues disabled. [README](../README.md) describes the Linux build system and links to upstream releases. [Changelog](../changelog.md) and [MEMORY](../MEMORY.md) provide technical history and pending work. Follow [AGENTS](../AGENTS.md) and [CLAUDE](../CLAUDE.md).
Documentation only. Builds, script tests and Actions NOT_RUN. Installation and device behavior NOT_TESTED.

## 3. Boundaries

Keep private paths, infrastructure details, settings, credentials and personal data out of public content. Preserve upstream scripts, workflows and English user guidance. No builds, tags, releases or deployment under this PR.

## 4. Next step and rollback

SELF_REVIEW_ONLY / REVIEW_PENDING. Independently review the exact PR diff for public safety and verify all navigation from a fresh checkout. Leave the PR in draft or revert the specific documentation commit on its branch with `[skip ci]`. Keep master unchanged. Any future binary replacement requires approval, a backup and a previously verified binary with matching SHA-256 for rollback.
