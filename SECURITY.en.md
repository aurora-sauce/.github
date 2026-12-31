# 🔐 Security Policy

![aurorasauce illustration: aurora-colored pot with geometric shapes](assets/aurorasauce-docs.jpg)

[English](SECURITY.en.md) | [日本語](SECURITY.md)

## 📌 Reporting a vulnerability

Please do not open a public issue for security problems. Use
GitHub's private vulnerability reporting instead:
**Security** tab of the affected repository →
**Report a vulnerability**.

If that is not available, open an issue that only says you have a
security report and asks for a private contact route, without
including the details.

## 🛡️ Scope

Aurora Sauce Language is a learning project. The interpreter runs
`.asl` programs locally; file and network access from programs is
intentionally limited. Reports about escaping those limits,
crashing the interpreter with crafted input, or leaking secrets
through error messages are in scope.

## ⏱️ Response

This is a small personal project, so responses may take a while.
Fixes land in the next patch release where practical.
