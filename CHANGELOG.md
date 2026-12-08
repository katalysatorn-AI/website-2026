# Changelog

All notable changes to the website, one section per release. Versions follow [Semantic Versioning](https://semver.org).

## 1.0.1 (2026-12-09)

### Changed
- The project moved to the `katalysatorn-AI` GitHub organization. Links and git remotes now point to `github.com/katalysatorn-AI/website-2026`; the old URLs redirect. Images are now published as `ghcr.io/katalysatorn-ai/website`; switch your compose file to the new name. The old `ghcr.io/katalysatorn/website` images stay available but get no new releases.

## 1.0.0 (2026-12-06)

### Added
- The site is published as a Docker image on GHCR, so it can be deployed without building it yourself (#2).
