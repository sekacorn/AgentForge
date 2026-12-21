# Forge (AgentForge)

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**コスト意識、セキュリティ、ガバナンスを組み込んだオープンソースのマルチエージェント・オーケストレーション基盤。**

> この文書は英語版 [README](README.md) の翻訳による要約です。内容は英語版が優先されます。最終同期日：2026-12-21。ネイティブ話者による改善を歓迎します。

Beta · Apache-2.0 · Python 3.11〜3.13 · 最新版：[![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/)

## 概要

Forge は、協調する複数の AI エージェントを構築・実行・最適化・統制するための基盤です。スーパーバイザーが目標を分解して並列のワーカーに割り当て、コストを追跡し、ツールを制限し、検証可能な監査証跡を残します。PyPI のパッケージ名は `agentforge-oss`、インポート名は `forge` です。決定論的なオフラインプロバイダにより、API キーなしですぐに動作します。

このプロジェクトは [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) エコシステムの一部で、単独でも利用できます。Linux of AI は独立したオープンソースプロジェクトであり、Linux Foundation との提携・承認・後援の関係はありません。

## 機能

- マルチエージェントのオーケストレーション（スーパーバイザー + 並列ワーカー）と、モデルの自動ルーティング（`cost_optimized`、`quality_first`、`balanced`、`fixed`）
- プロバイダ：Anthropic、OpenAI、Amazon Bedrock、Ollama（明示的な有効化が必要）、OpenAI 互換エンドポイント、オフラインの決定論的プロバイダ
- 実行前の予算チェックとステップごとの上限。実行・モデル・エージェントごとのトークンとコスト集計
- ツールのサンドボックス（許可・拒否リスト、タイムアウト、危険なツールはデフォルト拒否）、RBAC、プロンプトインジェクションのヒューリスティック、PII マスキング
- SHA-256 ハッシュチェーンによる改ざん検知可能な監査ログ（`forge audit`）と Policy as Code によるガバナンス
- ポータブルなメモリ（`agent-memory.v1`）：エクスポート、インポート、隔離、レビュー
- MCP ツールコネクタ（`[mcp]` エクストラ）：定義ハッシュによる承認、ラグプル対策、デフォルト拒否でのツール公開、`forge tools inventory`

## インストール

```bash
pip install agentforge-oss
pip install "agentforge-oss[anthropic,openai]"
pip install "agentforge-oss[mcp]"
```

## クイックスタート

```bash
forge run "Plan a product launch and calculate 15% of 3,400" --verbose
forge models
forge audit
forge memory export ./memory-export
forge mcp status
```

## 制限事項

- ホスト型プロバイダ（Anthropic、OpenAI、Bedrock、OpenAI 互換）は、CI で各プロバイダの形を模したオフラインのフェイク（provider-shaped offline fakes）に対して検証しており、実際のベンダーアカウントでは検証していません。
- Forge はアプリケーションレベルの制御を提供しますが、信頼できないコードを実行する際の OS レベルの隔離の代わりにはなりません。そうしたツールはコンテナや microVM で実行してください。
- 1 つの監査ファイルを複数プロセスで共有する場合、書き込みの調整は運用者の責任です。
- Beta 版のため、1.0 までに API が変わる可能性があります。

## セキュリティ

| アドバイザリ | 影響を受けるバージョン | 修正バージョン |
|---|---|---|
| [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5): プロバイダのエラーやリクエスト URL を通じて、認証情報が例外メッセージ、トレースバック、ログに漏れる可能性 | `<= 0.5.5` | `0.5.6` |

脆弱性は Security タブの **Report a vulnerability**（GitHub の非公開脆弱性報告）からご報告ください。公開 issue は使わないでください。詳しくは [SECURITY.md](SECURITY.md) をご覧ください。

## 完全なドキュメント（英語）

コマンド、設定、API、制限事項の全体は英語版 [README](README.md) をご覧ください。

## ライセンス

[Apache License 2.0](LICENSE) で提供されています。
