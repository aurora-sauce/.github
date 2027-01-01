![aurorasauce banner: a bowl of sauce with aurora-colored steam and tomatoes](../assets/aurorasauce-banner.jpg)

# 🍅 Aurora Sauce Language

![aurorasauce illustration: aurora-colored pot with geometric shapes](../assets/aurorasauce-docs.jpg)

[日本語](README.md) | [English](README.en.md)

A small, cooking-themed programming language for learning. **Code it. Mix it. Taste it.**

## 📌 Overview

| Item | Details |
| --- | --- |
| Purpose | Recipe-inspired educational programming language (`.asl` files, `asl` command) |
| Status | Early development (language specification and implementation may still change) |
| Latest core release | [`v2.71.3`](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) (published 2027-01-01) |
| Latest VS Code extension | [`v0.1.4`](https://github.com/aurora-sauce/vscode-aurorasauce/releases/tag/v0.1.4) (Marketplace: `i-mabu.aurorasauce`) |
| Official site | https://aurorasauce.vercel.app |
| Playground | https://aurorasauce.vercel.app/playground |
| License | Apache License 2.0 |

## 📦 Install (Published Releases)

The latest published release [`v2.71.3`](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) distributes one-line installers (`install.sh` / `install.ps1`), standalone binaries (Go and Rust), and the PyPI package, alongside `SHA256SUMS` and Homebrew / Scoop manifests (`asl.rb` / `asl-rust.rb` / `asl.json` / `asl-rust.json`; external tap / bucket unpublished).

| Distribution | Platforms | Python | Source / Command | Notes |
| --- | --- | --- | --- | --- |
| One-line installer (recommended) | macOS / Linux / Windows | Not required | `curl -fsSL https://raw.githubusercontent.com/aurora-sauce/aurorasauce/main/install.sh \| sh` / `irm https://raw.githubusercontent.com/aurora-sauce/aurorasauce/main/install.ps1 \| iex` | SHA-256 verified; Go default (`--runtime rust` / `-Runtime rust` for Rust) |
| Go standalone binary | Linux (amd64 / arm64), macOS (arm64), Windows (amd64) | Not required | `asl-go-<os>-<arch>` from [GitHub Releases](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) | Single binary with `run` / `repl` / `check` / `format` / `lsp` / `self-update` |
| Rust standalone binary | Linux (amd64 / arm64), macOS (arm64), Windows (amd64) | Not required | `asl-rust-<os>-<arch>` from [GitHub Releases](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) | Same CLI as the Go build in a single binary |
| PyPI (Python runtime) | Python 3.11+ | Required | `python -m pip install aurora-sauce-language` | `aurora-sauce-language` `2.71.3` (wheel and sdist available) |

```bash
# 📌 Verify installation and check for updates
asl --version
asl self-update --check
asl run examples/hello.asl
```

To try basic syntax without installing anything, open the browser [playground](https://aurorasauce.vercel.app/playground) (runs locally in your browser).

## 🧩 Editor Support (VS Code Extension)

[vscode-aurorasauce](https://github.com/aurora-sauce/vscode-aurorasauce) `v0.1.4` is available on both the VS Code Marketplace and GitHub Releases.

| Method | Link / ID | Notes |
| --- | --- | --- |
| VS Code Marketplace | [Aurora Sauce Language (`i-mabu.aurorasauce`)](https://marketplace.visualstudio.com/items?itemName=i-mabu.aurorasauce) | Search in Extensions view for install and automatic updates |
| GitHub Release (VSIX) | [`aurorasauce-vscode-0.1.4.vsix`](https://github.com/aurora-sauce/vscode-aurorasauce/releases/tag/v0.1.4) | Version pinning and offline install (`SHA256SUMS` included) |

## 🗂️ Repositories

| Repository | Role | Latest Published / Live URL |
| --- | --- | --- |
| [`aurora-sauce/aurorasauce`](https://github.com/aurora-sauce/aurorasauce) | Core runtimes (Go / Rust / Python), examples, documentation | [`v2.71.3`](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) / [PyPI](https://pypi.org/project/aurora-sauce-language/2.71.3/) |
| [`aurora-sauce/vscode-aurorasauce`](https://github.com/aurora-sauce/vscode-aurorasauce) | VS Code extension (highlighting, snippets, completion, hover, diagnostics, formatting, run) | [`v0.1.4`](https://github.com/aurora-sauce/vscode-aurorasauce/releases/tag/v0.1.4) / [Marketplace](https://marketplace.visualstudio.com/items?itemName=i-mabu.aurorasauce) |
| [`aurora-sauce/aurorasauce-site`](https://github.com/aurora-sauce/aurorasauce-site) | Official site and browser playground (static HTML / CSS / JS) | https://aurorasauce.vercel.app |
| [`aurora-sauce/.github`](https://github.com/aurora-sauce/.github) | Organization profile and shared community defaults | `main` (organization defaults) |

## 📝 Notes

| Item | Details |
| --- | --- |
| Specification | Early-stage learning project; syntax and behavior may still evolve |
| Language | User-facing messages and error messages are in Japanese |
| File I/O (core `asl`) | Provides file and path built-ins such as `read_file`, `write_file`, `list_files`, and `delete_file`, operating on UTF-8 files via working-directory-relative or absolute paths |
| Network (`.asl`) | No network I/O built-ins are provided to `.asl` programs (only string helpers such as URL encoding) |
| Browser playground | Runs solely in the browser with no external transmission; supports only basic syntax and 29 common built-ins, so `import` and file I/O require core `asl` |
