# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).
- A publish no longer re-signs RPMs already in the repository. Each
  signature carries a timestamp, so every publish changed every RPM under its
  old URL, and for the CDN's ten-minute cache dnf could fetch old bytes
  against new metadata and fail with "checksum doesn't match".

### Changed
- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).
- Gatehouse triage receives the review job's result (`review_result`), so a PR whose review died before posting anything is held instead of passing.

- Added the per-repo constitution as a v1.18.0 manifest (Package Repository):
  products, formats, signing key, smoke-test matrix and the hourly schedule.
- Constitution validation pinned to v1.18.0 via `constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.
- Added `LICENSE` (AGPL-3.0-or-later).
