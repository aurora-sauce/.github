# 🤝 Contributing

![aurorasauce illustration: aurora-colored pot with geometric shapes](assets/aurorasauce-docs.jpg)

[日本語](CONTRIBUTING.md) | [English](CONTRIBUTING.en.md)

Thanks for your interest in Aurora Sauce Language. This file is the shared default for the `aurora-sauce` organization; a repository's own `CONTRIBUTING` file takes precedence when present.

## 🐛 Where to Report Bugs and Ideas

Open an issue in the repository where the problem occurs. For security issues, do not open a public issue — follow [SECURITY.en.md](SECURITY.en.md).

| Repository | Scope | Helpful Details |
| --- | --- | --- |
| [`aurora-sauce/aurorasauce`](https://github.com/aurora-sauce/aurorasauce/issues) | Language spec, CLI, Go / Rust / Python runtimes, examples, docs | `asl --version`, runtime (Go / Rust / Python), OS, minimal `.asl`, full error |
| [`aurora-sauce/vscode-aurorasauce`](https://github.com/aurora-sauce/vscode-aurorasauce/issues) | Highlighting, snippets, completion, hover, diagnostics, formatting, VSIX | Extension version, `asl --version`, VS Code version, OS, steps to reproduce |
| [`aurora-sauce/aurorasauce-site`](https://github.com/aurora-sauce/aurorasauce-site/issues) | Official site, playground, links | URL, browser, OS, steps to reproduce |
| [`aurora-sauce/.github`](https://github.com/aurora-sauce/.github/issues) | Organization profile, shared docs, templates | File path, inconsistency, proposed fix |

## 🛠️ Making Changes

| Step | Action |
| --- | --- |
| 1. Branch | Create a working branch from `main` |
| 2. Keep it focused | Make small, scoped changes and add tests for behavior changes |
| 3. Verify locally | Follow the repository's README (e.g., `asl check` / `asl format --check`) and pass CI |
| 4. Open a PR | Explain what changed, why, verification results, and keep unreleased changes distinct |

## 📝 Style & Comment Conventions

| Topic | Convention |
| --- | --- |
| Messages | User-facing messages and error messages are in Japanese |
| Code comments | One-line emoji headings in Japanese (e.g., `# 📌 ...`, `# 💡 ...`) |
| READMEs and docs | Use Markdown tables for readability; Japanese `*.md` is canonical, English in `*.en.md` |
| Unreleased work | Do not present unreleased PRs or future distribution channels as already published |
