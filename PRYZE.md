# Pryze qtbase (placeholder fork)

A stand-in for Pryze's Qt fork, used to prove the build and release pipeline until the real fork replaces it.

- Branch `pryze/<qt version>` is upstream's `v<qt version>` tag plus our changes. Today the only changes are this file, the build workflow, and removing upstream's smoke-build workflow.
- Tagging a commit `pryze-v<qt version>-<n>` (e.g. `pryze-v6.11.1-1`) runs `.github/workflows/pryze-build.yml`, which publishes a release with the Windows build, the exact source (LGPL-3.0), and `SHA256SUMS`.
- `umt-desktop` downloads that release by repo and tag, so switching to the real fork is a two-line change there.
