# 📝 Changelog

[日本語](CHANGELOG.md) | [English](CHANGELOG.en.md)

Tracks notable changes to the `aurora-sauce` organization profile and shared community files (date-based, Keep a Changelog format). The Japanese [CHANGELOG.md](CHANGELOG.md) is canonical.

## [Unreleased]

### Changed & Fixed

| Area | Summary |
| --- | --- |
| Profile | Redesigned `profile/README(.en).md` with tables, aligned with published `v2.71.3` (one-line installers `install.sh` / `install.ps1`, `asl self-update`, Go / Rust standalone binaries, PyPI `2.71.3`, `SHA256SUMS`, Homebrew/Scoop manifest notes with external tap/bucket unpublished), VS Code extension `v0.1.4` (Marketplace `i-mabu.aurorasauce`, VSIX), and playground URL |
| Profile | Clarified `profile/README(.en).md` notes to distinguish core `asl` file/path built-ins (`read_file`, `write_file`, `list_files`, `delete_file`, etc.), the absence of `.asl` network I/O built-ins, and browser playground limits (29-builtin subset, no `import` or file I/O, no external transmission) |
| Community docs | Converted `README(.en).md`, `CONTRIBUTING(.en).md`, `SECURITY(.en).md`, `SUPPORT(.en).md`, `CODE_OF_CONDUCT(.en).md`, and `docs/release-draft(.en).md` to tables; fixed duplicated English paragraph in `README.md`, heading typo (`aurorasauce/.github`) in `README.en.md`, duplicate link in `SUPPORT.en.md`, and mixed Japanese text in `docs/release-draft.en.md` |
| Security | Documented per-repository Private Vulnerability Reporting status in `SECURITY(.en).md` (enabled on `aurora-sauce/aurorasauce` only), synced supported versions to core `v2.71.3` / extension `v0.1.4`, and aligned in-scope wording with core behavior (file/path built-ins exist, no `.asl` network I/O built-ins, browser playground has no external transmission or file I/O) |
| Release draft | Synced release references in `docs/release-draft(.en).md` to core `v2.71.3` and extension `v0.1.4` |
| Config & CI | Refined `.editorconfig` and issue/PR templates; expanded CI with missing required files, UTF-8/LF/final-newline checks, code-aware relative link checks, issue frontmatter validation, and YAML syntax validation |

## 2026-12-31

### Added

- Community-file and relative-link CI, plus weekly grouped Dependabot updates (limit 3)
- Installation instructions in the organization profile
- Release preparation draft (`docs/release-draft.md`)
- Banner image, explanatory illustrations, and flow diagrams across README and docs

### Changed

- Standardized README, profile, CONTRIBUTING, SECURITY, SUPPORT, and CODE_OF_CONDUCT on Japanese canonical files with `.en.md` counterparts
- Updated CI to Python 3.13 with `workflow_dispatch` and concurrency cancellation
