# 🔐 セキュリティポリシー

![aurorasauce 説明画像：オーロラ色の鍋と幾何学図形](assets/aurorasauce-docs.jpg)

[日本語](SECURITY.md) | [English](SECURITY.en.md)

セキュリティ上の脆弱性については、**公開 Issue を開かないでください**。秘密鍵や認証情報、個人情報を報告へ含めないでください。

## 📬 非公開の報告ルート

`aurora-sauce` 組織では、本体リポジトリ `aurora-sauce/aurorasauce` で GitHub の非公開脆弱性報告（Private Vulnerability Reporting）を有効にしています。拡張・サイト・共通リポジトリの脆弱性も、対象リポジトリ名を明記して `aurora-sauce/aurorasauce` の非公開報告フォームへお送りください。

| リポジトリ | GitHub 非公開脆弱性報告 | 報告方法 |
| --- | --- | --- |
| [`aurora-sauce/aurorasauce`](https://github.com/aurora-sauce/aurorasauce/security/advisories/new) | **有効** | **Security** タブ → **Report a vulnerability** から非公開で報告 |
| `aurora-sauce/vscode-aurorasauce` | 無効 | [`aurora-sauce/aurorasauce` の非公開報告](https://github.com/aurora-sauce/aurorasauce/security/advisories/new) へ対象リポジトリ名を明記して報告 |
| `aurora-sauce/aurorasauce-site` | 無効 | [`aurora-sauce/aurorasauce` の非公開報告](https://github.com/aurora-sauce/aurorasauce/security/advisories/new) へ対象リポジトリ名を明記して報告 |
| `aurora-sauce/.github` | 無効 | [`aurora-sauce/aurorasauce` の非公開報告](https://github.com/aurora-sauce/aurorasauce/security/advisories/new) へ対象リポジトリ名を明記して報告 |

上記のフォームが利用できない場合は、詳細を書かずに「セキュリティ報告があるため非公開の連絡経路を希望する」旨のみを Issue でお知らせください。

## 🛡️ サポート対象と範囲

| 項目 | 内容 |
| --- | --- |
| サポート対象バージョン | 最新公開リリースのみ（本体 `v2.71.3` / VS Code 拡張 `v0.1.4`） |
| 対象となる報告 | 細工した入力による処理系のクラッシュ、エラーやログを通じた秘密情報の漏洩、ブラウザ版プレイグラウンドでの意図しない外部送信・ファイル入出力や VS Code 拡張での危険な動作（本体 `asl` 自体はファイル・パス操作組み込みを備え、`.asl` 向けネットワーク入出力組み込みは持っていません） |
| 報告に添える情報 | 対象リポジトリとバージョン（`asl --version` 等）、実行系（Go / Rust / Python）、最小の再現 `.asl` |

## ⏱️ 対応方針

| 項目 | 目安 |
| --- | --- |
| 応答速度 | 小さな個人プロジェクトのため、返信・調査に時間がかかる場合があります |
| 修正方針 | 確認できた問題は、可能な範囲で次回のパッチリリースに含めます |
