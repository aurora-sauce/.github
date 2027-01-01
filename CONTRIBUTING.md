# 🤝 コントリビューション

![aurorasauce 説明画像：オーロラ色の鍋と幾何学図形](assets/aurorasauce-docs.jpg)

[日本語](CONTRIBUTING.md) | [English](CONTRIBUTING.en.md)

Aurora Sauce Language への関心をありがとうございます。このファイルは `aurora-sauce` 組織の共通の既定です。各リポジトリ側に `CONTRIBUTING.md` がある場合は、そちらが優先されます。

## 🐛 不具合・提案の報告先

問題が起きたリポジトリを選んで Issue を立ててください。セキュリティ上の問題は公開 Issue に書かず、[SECURITY.md](SECURITY.md) に従ってください。

| リポジトリ | 対象範囲 | 添えると助かる情報 |
| --- | --- | --- |
| [`aurora-sauce/aurorasauce`](https://github.com/aurora-sauce/aurorasauce/issues) | 言語仕様、CLI、Go / Rust / Python 処理系、サンプル、ドキュメント | `asl --version`、実行系（Go / Rust / Python）、OS、最小の `.asl`、エラー全文 |
| [`aurora-sauce/vscode-aurorasauce`](https://github.com/aurora-sauce/vscode-aurorasauce/issues) | ハイライト、スニペット、補完、ホバー、診断、整形、VSIX | 拡張版、`asl --version`、VS Code 版、OS、再現手順 |
| [`aurora-sauce/aurorasauce-site`](https://github.com/aurora-sauce/aurorasauce-site/issues) | 公式サイト、プレイグラウンド、リンク | URL、ブラウザ、OS、表示崩れや再現手順 |
| [`aurora-sauce/.github`](https://github.com/aurora-sauce/.github/issues) | 組織プロフィール、共通ドキュメント、テンプレート | 対象ファイルパス、不整合の内容、改善案 |

## 🛠️ 変更の進め方

| 手順 | 内容 |
| --- | --- |
| 1. ブランチ作成 | `main` から作業用の別ブランチを作成します |
| 2. 小さな変更 | 目的を絞り、挙動が変わる場合はテストを追加します |
| 3. ローカル確認 | 対象リポジトリの README に従い、テスト・検査（例: `asl check` / `asl format --check`）を通します |
| 4. PR 作成 | 何をなぜ変えたか、検証結果、未リリース変更の有無を明記します |

## 📝 文言・コメント規約

| 項目 | 規約 |
| --- | --- |
| メッセージ | ユーザー向け文言とエラーメッセージは日本語 |
| コードコメント | 絵文字付き 1 行形式で見出し・意図を日本語で記述（例: `# 📌 ...`、`# 💡 ...`） |
| README・文書 | 視認性のため表形式を活用し、日本語版を正本・英語版を `.en.md` で管理 |
| 未リリース変更 | 未公開の PR・機能・配布手段を公開済みとして記述しない |
