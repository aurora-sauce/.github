![aurorasauce バナー：オーロラ色の湯気が立つソースの器とトマト](../assets/aurorasauce-banner.jpg)

# 🍅 Aurora Sauce Language

![aurorasauce の流れ図：材料、レシピ、味見、仕上げる](../assets/aurorasauce-flow.jpg)

[日本語](README.md) | [English](README.en.md)

オーロラソースをテーマにした、学習用の小さなプログラミング言語処理系です。**Code it. Mix it. Taste it.**

## 📌 概要

| 項目 | 内容 |
| --- | --- |
| 対象用途 | 料理レシピ風の学習用プログラミング言語（拡張子 `.asl`、コマンド `asl`） |
| 状態 | 開発中（初期開発段階・言語仕様と実装は変更される場合あり） |
| 公開中の本体版 | [`v2.71.3`](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3)（2027-01-01 公開） |
| 公開中の VS Code 拡張 | [`v0.1.4`](https://github.com/aurora-sauce/vscode-aurorasauce/releases/tag/v0.1.4)（Marketplace: `i-mabu.aurorasauce`） |
| 公式サイト | https://aurorasauce.vercel.app |
| プレイグラウンド | https://aurorasauce.vercel.app/playground |
| ライセンス | Apache License 2.0 |

## 📦 導入（公開済みリリース）

最新公開リリース [`v2.71.3`](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) では、ワンラインインストーラー（`install.sh` / `install.ps1`）、単体バイナリ（Go 版 / Rust 版）、PyPI パッケージを配布しています。検証用の `SHA256SUMS` と Homebrew / Scoop マニフェスト（`asl.rb` / `asl-rust.rb` / `asl.json` / `asl-rust.json`、外部 Tap / Bucket は未公開）も添付しています。

| 配布形態 | 対象環境 | Python | 入手先 / 導入コマンド | 備考 |
| --- | --- | --- | --- | --- |
| ワンライン導入（推奨） | macOS / Linux / Windows | 不要 | `curl -fsSL https://raw.githubusercontent.com/aurora-sauce/aurorasauce/main/install.sh \| sh` / `irm https://raw.githubusercontent.com/aurora-sauce/aurorasauce/main/install.ps1 \| iex` | SHA-256 検証付き・既定 Go 版（`--runtime rust` / `-Runtime rust` で切替可） |
| Go 単体バイナリ | Linux (amd64 / arm64)・macOS (arm64)・Windows (amd64) | 不要 | [GitHub Releases](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) の `asl-go-<os>-<arch>` | `run` / `repl` / `check` / `format` / `lsp` / `self-update` を単一ファイルに収録 |
| Rust 単体バイナリ | Linux (amd64 / arm64)・macOS (arm64)・Windows (amd64) | 不要 | [GitHub Releases](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) の `asl-rust-<os>-<arch>` | Go 版と同じ CLI を単一ファイルに収録 |
| PyPI（Python 版） | Python 3.11+ | 必要 | `python -m pip install aurora-sauce-language` | `aurora-sauce-language` `2.71.3`（wheel / sdist 配布あり） |

```bash
# 📌 導入後の動作確認と更新チェック
asl --version
asl self-update --check
asl run examples/hello.asl
```

インストールせずに基本構文だけ試したい場合は、ブラウザ内の [プレイグラウンド](https://aurorasauce.vercel.app/playground)（外部送信なし）が使えます。

## 🧩 エディタ支援（VS Code 拡張）

[vscode-aurorasauce](https://github.com/aurora-sauce/vscode-aurorasauce) の `v0.1.4` は、VS Code Marketplace と GitHub Releases の両方から導入できます。

| 導入方法 | 入手先・ID | 特徴 |
| --- | --- | --- |
| VS Code Marketplace | [Aurora Sauce Language (`i-mabu.aurorasauce`)](https://marketplace.visualstudio.com/items?itemName=i-mabu.aurorasauce) | 拡張機能ビューから検索して導入・自動更新 |
| GitHub Release（VSIX） | [`aurorasauce-vscode-0.1.4.vsix`](https://github.com/aurora-sauce/vscode-aurorasauce/releases/tag/v0.1.4) | 版固定・オフライン導入（`SHA256SUMS` 添付） |

## 🗂️ リポジトリ一覧

| リポジトリ | 役割 | 最新公開版 / 公開先 |
| --- | --- | --- |
| [`aurora-sauce/aurorasauce`](https://github.com/aurora-sauce/aurorasauce) | 処理系（Go / Rust / Python）、サンプル、ドキュメント | [`v2.71.3`](https://github.com/aurora-sauce/aurorasauce/releases/tag/v2.71.3) / [PyPI](https://pypi.org/project/aurora-sauce-language/2.71.3/) |
| [`aurora-sauce/vscode-aurorasauce`](https://github.com/aurora-sauce/vscode-aurorasauce) | VS Code 拡張（ハイライト、スニペット、補完、ホバー、診断、整形、実行） | [`v0.1.4`](https://github.com/aurora-sauce/vscode-aurorasauce/releases/tag/v0.1.4) / [Marketplace](https://marketplace.visualstudio.com/items?itemName=i-mabu.aurorasauce) |
| [`aurora-sauce/aurorasauce-site`](https://github.com/aurora-sauce/aurorasauce-site) | 公式サイトとブラウザ版プレイグラウンド（静的 HTML / CSS / JS） | https://aurorasauce.vercel.app |
| [`aurora-sauce/.github`](https://github.com/aurora-sauce/.github) | 組織プロフィールと共通コミュニティファイル・テンプレート | `main`（組織全体の既定） |

## 📝 注意事項

| 項目 | 内容 |
| --- | --- |
| 言語仕様 | 初期開発段階のため、仕様や実装は今後も変わる場合があります |
| 表示言語 | ユーザー向けメッセージ・エラーメッセージは日本語です |
| ファイル入出力（本体 `asl`） | `read_file` / `write_file` / `list_files` / `delete_file` などのファイル・パス操作組み込みを備えており、作業フォルダ基準の相対パスおよび絶対パスを扱えます（UTF-8） |
| ネットワーク（`.asl`） | `.asl` プログラムから利用できるネットワーク入出力の組み込みはありません（URL エンコード等の文字列変換のみ） |
| ブラウザ版プレイグラウンド | ブラウザ内でのみ実行され外部送信は行いません。基本構文とよく使う 29 種の抜粋版のため、`import` やファイル入出力は非対応です（本体 `asl` を使用してください） |
