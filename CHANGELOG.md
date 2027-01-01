# 📝 更新履歴

[日本語](CHANGELOG.md) | [English](CHANGELOG.en.md)

`aurora-sauce` 組織のプロフィールと共通コミュニティファイルの主な変更を記録します。形式は Keep a Changelog に従い、版番号は付けず日付で記録します。日本語版が正本です。

## [Unreleased]

### 変更・修正

| 区分 | 内容 |
| --- | --- |
| プロフィール | `profile/README(.en).md` を表形式へ刷新し、公開済みの `v2.71.3`（ワンラインインストーラー `install.sh` / `install.ps1`・`asl self-update`・Go / Rust 単体バイナリ・PyPI `2.71.3`・`SHA256SUMS`・Homebrew / Scoop マニフェスト添付注記・外部 Tap / Bucket 未公開）、VS Code 拡張 `v0.1.4`（Marketplace `i-mabu.aurorasauce`・VSIX）、プレイグラウンド URL へ整合 |
| プロフィール | `profile/README(.en).md` の注意事項を修正し、本体 `asl` のファイル・パス操作組み込み（`read_file` / `write_file` / `list_files` / `delete_file` 等）・`.asl` 向けネットワーク入出力組み込みなし・ブラウザ版プレイグラウンドの制約（抜粋 29 種・`import` とファイル入出力は非対応・外部送信なし）を区別して明記 |
| 共通文書 | `README(.en).md`、`CONTRIBUTING(.en).md`、`SECURITY(.en).md`、`SUPPORT(.en).md`、`CODE_OF_CONDUCT(.en).md`、`docs/release-draft(.en).md` を表形式化。`README.md` の重複英語段落、`README.en.md` の見出し誤記（`aurorasauce/.github`）、`SUPPORT.en.md` の重複リンク、`docs/release-draft.en.md` の日本語混在を解消 |
| セキュリティ | `SECURITY(.en).md` へ各リポジトリの GitHub 非公開脆弱性報告の有効化状況（`aurora-sauce/aurorasauce` のみ有効）を明記。サポート対象版を本体 `v2.71.3` / 拡張 `v0.1.4` へ同期し、報告対象記述を本体実態（ファイル・パス操作組み込みあり、`.asl` 向けネットワーク入出力組み込みなし、プレイグラウンドは外部送信・ファイル入出力なし）と整合 |
| リリース下書き | `docs/release-draft(.en).md` の参照版を本体 `v2.71.3` / 拡張 `v0.1.4` へ同期 |
| 設定・CI | `.editorconfig` と Issue / PR テンプレートを整理し、CI へ必須ファイル追加・UTF-8/LF/末尾改行検査・コードブロック除外の相対リンク検査・Issue フロントマター検査・YAML 構文検証を追加 |

## 2026-12-31

### 追加

- 組織共通ファイルの必須ファイル・相対リンク検査 CI と、Dependabot（週次・グループ化・上限 3 件）を追加した
- 組織プロフィールへ導入手順を追加した
- リリース準備の下書き（`docs/release-draft.md`）を追加した
- README・docs・CONTRIBUTING・SECURITY 等へバナー画像・説明画像・流れ図を追加した

### 変更

- README・プロフィール・CONTRIBUTING・SECURITY・SUPPORT・CODE_OF_CONDUCT を日本語正本に統一した（英語版は `.en.md`）
- CI を Python 3.13 へ更新し、手動実行と同時実行の打ち切りを追加した
