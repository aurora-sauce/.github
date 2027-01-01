# 🔐 Security Policy

![aurorasauce illustration: aurora-colored pot with geometric shapes](assets/aurorasauce-docs.jpg)

[日本語](SECURITY.md) | [English](SECURITY.en.md)

Please **do not open a public issue** for security vulnerabilities. Do not include secrets, credentials, or personal information in any report.

## 📬 Private Reporting Channels

GitHub Private Vulnerability Reporting is enabled on the core repository `aurora-sauce/aurorasauce`. For vulnerabilities in the extension, website, or `.github` repository, please submit them through the `aurora-sauce/aurorasauce` private advisory form and note the affected repository.

| Repository | Private Vulnerability Reporting | How to Report |
| --- | --- | --- |
| [`aurora-sauce/aurorasauce`](https://github.com/aurora-sauce/aurorasauce/security/advisories/new) | **Enabled** | **Security** tab → **Report a vulnerability** |
| `aurora-sauce/vscode-aurorasauce` | Disabled | Report via [`aurora-sauce/aurorasauce` private advisory](https://github.com/aurora-sauce/aurorasauce/security/advisories/new) naming the repo |
| `aurora-sauce/aurorasauce-site` | Disabled | Report via [`aurora-sauce/aurorasauce` private advisory](https://github.com/aurora-sauce/aurorasauce/security/advisories/new) naming the repo |
| `aurora-sauce/.github` | Disabled | Report via [`aurora-sauce/aurorasauce` private advisory](https://github.com/aurora-sauce/aurorasauce/security/advisories/new) naming the repo |

If the form is unavailable, open an issue that only asks for a private contact route without sharing any vulnerability details.

## 🛡️ Supported Versions & Scope

| Item | Details |
| --- | --- |
| Supported versions | Latest published releases only (core `v2.71.0` / VS Code extension `v0.1.4`) |
| In-scope reports | Crashing the runtime with crafted input, leaking secrets via errors or logs, unintended external transmission or file I/O in the browser playground, or unsafe behavior in the VS Code extension (core `asl` intentionally provides file/path built-ins and has no `.asl` network I/O built-ins) |
| Helpful details | Affected repository and version (`asl --version`, etc.), runtime (Go / Rust / Python), minimal `.asl` reproducer |

## ⏱️ Response Expectations

| Item | Expectation |
| --- | --- |
| Response time | Small personal project; replies and triage may take a while |
| Remediation | Confirmed fixes land in the next patch release where practical |
