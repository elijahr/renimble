# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Changed
- Updated Polyform project template from `v0.8.1` to `v0.9.0`, migrating dependency version updates to Renovate-only (removing `.github/dependabot.yml` and `.github/workflows/dependabot-verify.yml`), setting `rangeStrategy: "update-lockfile"` with grouped package rules in `.github/renovate.json`, and adding `.github/workflows/renovate-verify.yml`.
- Updated Polyform project template from `v0.2.2` to `v0.8.1`, adding bounded per-suite test execution (`runSuite` + portable `scripts/bounded_run.nim`), fast bundled unit test runner (`just test-fast`), cross-workspace compiler caching (`config.nims` with `-ffile-prefix-map` and `ccache`), Nimony compatibility check (`just check-nimony` and CI step), branch protection scripts/rulesets (`.github/rulesets/main-protection.json`, `scripts/protect_repo.py`), and onboarding provenance tooling (`scripts/onboard.py`).

## [0.1.2] - 2026-10-31

### Security
- Gated `@renimble` PR comment commands in `.github/workflows/renimble-comments.yml` to repository `OWNER`, `MEMBER`, and `COLLABORATOR` roles.

### Changed
- Adopted Polyform v0.2.2 `pure_nim` template architecture and CI verification workflows.

### Fixed
- **Adversarial Audit Pillar 1 (Shelfware Integration)**: Wired `compiler.nim` version synchronization into `renimble.nim` to update GitHub Actions workflows (`.github/workflows/*.yml`), asdf / mise (`.tool-versions`), and mise (`.mise.toml`) upon compiler bumps.
- **Adversarial Audit Pillar 1 (GitOps PR Lifecycle)**: Implemented `createPullRequest` in `pr.nim` and integrated end-to-end branch push and PR creation in CI mode (`cmCi`).
- **Adversarial Audit Pillar 2 (Robust Tag Parsing)**: Hardened `upstream.nim:parseGitLsRemoteTags` against non-SemVer Git tags (e.g. `nightly`, `devel`, `alpha`), preventing unhandled `ValueError` crashes.
- **Adversarial Audit Pillar 2 (Prerelease Suppression)**: Configured `upstream.nim:getLatestRelease` to prioritize stable releases over unstable alphas/betas by default unless tracking prereleases.
- **Adversarial Audit Pillar 2 (HTTP Client Cleanup)**: Ensured `registry.nim:fetchRegistry` closes HTTP connections via `finally: client.close()`.
- **Adversarial Audit Pillar 3 (Interval Tree `!=` Deconstruction)**: Replaced degenerate empty interval representation of `voNe` with `singleConstraintToIntervals` decomposing `!=` into disjoint intervals `(-inf, target) U (target, +inf)`.
- **Adversarial Audit Pillar 3 (URL Lockfile Recognition)**: Fixed `lockfile.nim:findDanglingDependencies` to recognize canonical cleaned package names from URL requirements, eliminating false-positive dangling warnings.
- **Adversarial Audit Pillar 4 (Carcass Purge)**: Purged obsolete legacy config alias from `types.nim` and eliminated duplicate `cleanPkgName` and `isRequiresStatement` definitions.
- **Adversarial Audit Pillar 5 (Green Mirage Elimination)**: Replaced loose substring test assertions with exact structural object equality across compiler and workflow updaters, added negative controls for invalid tags, prereleases, and URL requirements.

### Added
- Add real-world Nimble package fixtures (zippy, yaml, cligen, multi-line requires, #head pins, feature flags) and full local Git operations engine in pr.nim with CLI integration
- Add comprehensive adversarial test suite and negative controls (19 tests) with hardened parser, rewriter, and lockfile validation
