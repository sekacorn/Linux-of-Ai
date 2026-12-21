<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.svg">
    <img src="assets/brand/logo-light.svg" alt="Linux of AI" width="360">
  </picture>
</h1>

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

<p align="center">
  <strong>無料・オープン・ポータブルな AI インフラストラクチャ。</strong><br>
  どの AI ベンダーからも、低コストかつ証明可能な形で離れられるように。
</p>

> この文書は英語版 [README](README.md) の翻訳による要約です。内容は英語版が優先されます。最終同期日：2026-12-21。ネイティブ話者による改善を歓迎します。

> **独立したプロジェクトです。** Linux of AI は独立したオープンソースプロジェクトであり、Linux Foundation との提携・承認・後援の関係は一切ありません。「Linux of AI」は、オープンでポータブルな AI インフラのエコシステムを表す説明的な名称です。OS やカーネルではありません。

## 概要

ベンダーはシステムが**動く**場所であり、あなたの Git リポジトリはシステムが**定義される**場所です。Linux of AI は、それぞれ単独でも使える 8 つの Python パッケージで構成され、検査でき、ガバナンスが効き、計測でき、置き換えられ、単一ベンダーに閉じ込められない AI システムの構築を支援します。

### パッケージ

| プロジェクト | パッケージ（PyPI 最新版） | 役割 |
|---|---|---|
| [AgentForge](https://github.com/sekacorn/AgentForge) | [![agentforge-oss](https://img.shields.io/pypi/v/agentforge-oss.svg?label=agentforge-oss)](https://pypi.org/project/agentforge-oss/) | マルチエージェントのオーケストレーション：モデルルーティング、予算管理、サンドボックス化されたツール、ポータブルなメモリ、MCP コネクタ |
| [AgentPolicyPack](https://github.com/sekacorn/AgentPolicyPack) | [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/) | エージェントの操作に対する、決定論的でフェイルクローズドな Policy as Code |
| [AIAuditLog](https://github.com/sekacorn/AIAuditLog) | [![aiauditlog](https://img.shields.io/pypi/v/aiauditlog.svg?label=aiauditlog)](https://pypi.org/project/aiauditlog/) | 改ざん検知可能な監査イベント（RFC 8785 正規化 JSON、SHA-256 チェーン） |
| [AIMeter](https://github.com/sekacorn/AIMeter) | [![aimeter-oss](https://img.shields.io/pypi/v/aimeter-oss.svg?label=aimeter-oss)](https://pypi.org/project/aimeter-oss/) | 利用量、コスト、成功した成果あたりのコスト |
| [ModelSwapBench](https://github.com/sekacorn/ModelSwapBench) | [![modelswapbench](https://img.shields.io/pypi/v/modelswapbench.svg?label=modelswapbench)](https://pypi.org/project/modelswapbench/) | モデル置き換えのベンチマークとベンダー離脱レポート |
| [OpenOntologyLite](https://github.com/sekacorn/OpenOntologyLite) | [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/) | ポータブルなビジネス上の意味定義。JSON-LD エクスポート（OpenOntologyLite envelope）付き |
| [PrivateAIStack](https://github.com/sekacorn/PrivateAIStack) | [![privateaistack](https://img.shields.io/pypi/v/privateaistack.svg?label=privateaistack)](https://pypi.org/project/privateaistack/) | ローカルファーストのデプロイ：Ollama、PostgreSQL RAG、ガバナンス付きコードレビュー |
| [AI Infrastructure Suite](https://github.com/sekacorn/AI-Infrastructure-Suite) | [![ai-infrastructure-suite](https://img.shields.io/pypi/v/ai-infrastructure-suite.svg?label=ai-infrastructure-suite)](https://pypi.org/project/ai-infrastructure-suite/) | 統合インストーラ、診断、ベンダー離脱レポート |

すべてのパッケージは Beta 版で、Apache-2.0 ライセンス、デフォルトでオフライン動作、Python 3.11〜3.13 に対応しています。

### ベンダー離脱レポート：12 のベクトル

`ai-suite exit-report` は、ベンダーから離れる難しさを 12 のベクトルで評価します。各ベクトルは 0（最もポータブル）から 100（最もロックイン、または証拠なし）までです。

ポリシー `policies` · プロンプト `prompts` · 埋め込み `embeddings` · ファインチューニング `fine_tunes` · メモリ `memory` · 監査履歴 `audit_history` · コスト履歴 `cost_history` · ツールコネクタ `tool_connectors` · ID `identities` · オントロジー `ontology` · 契約条件 `contract_terms` · モデルプロバイダ `model_providers`

レポートの各行には、スキャナ自身が再実行したチェックと、運用者の申告（attested）にとどまる主張が明記されます。スイートがモデルを実行することはありません。リストアは決定論的なオフラインの模擬プロファイルに対して検証されるもので、実際のベンダーでのリストアではありません。契約条件は常に attested であり、attested の証拠だけで 0 点になることはありません。詳しくは[離脱レポートのドキュメント](https://github.com/sekacorn/AI-Infrastructure-Suite/blob/main/docs/exit-report.md)（英語）をご覧ください。

### 各フェーズの成果

| フェーズ | 成果 |
|---|---|
| 0 | 全パッケージを 12 のベクトルでロックイン監査し、ベンダー離脱クイックスタートを用意。 |
| 1 | `ai-suite exit-report`：バージョン付きスキーマとダイジェストに紐づく主張を備えた、オフラインの証拠レポート。 |
| 2 | [3 プロファイルのリストアデモ](examples/restore-demo/)：内容・振る舞い・再エクスポートの 3 つのゲートを、各プロバイダの形を模したオフラインのフェイク（provider-shaped offline fakes）に対して検証。連鎖移行を含みます。実際のベンダーでのリストアではありません。 |
| 3a | 埋め込みのロックイン検出（`embedding-portability.v1`）。保持されたソーステキストとベクトルのダイジェストから評価。 |
| 3b | 組み込みモデルによる再埋め込み。運用者が宣言した閾値に対し、**近傍一致度**（neighborhood agreement。検索品質ではありません）で比較。 |
| モデルプロバイダ | 評価基準 2：プロバイダの一覧と、テスト済み代替手段のベンチマーク証拠（`swap-evidence`）による `model_providers` ベクトル。 |
| 4a | ポータブルなエージェントメモリ（`agent-memory.v1`）：AgentForge でのエクスポート・インポート・隔離・レビュー、PrivateAIStack でのエクスポート、スイートでの評価。 |
| 4b | MCP ツールコネクタ：定義ハッシュによる承認、ラグプル（ツール定義のすり替え）対策、デフォルト拒否のルールでの Forge ツールの公開、そしてすべてのツールがバックエンドを宣言する `tool-inventory.v1`（ベンダー専用のバックエンドは 75 または 100）。 |

## クイックスタート

オフラインで完結するベンダー離脱用のワークスペースを生成します。

```bash
python scripts/create_vendor_exit_project.py my-ai-exit-check
cd my-ai-exit-check
python run.py
```

決定論的な架空のデータを使い、Python 標準ライブラリだけで動作し、外部 API は一切呼び出しません。詳しくは [Quickstart Kit ガイド](docs/quickstart-kit.md)（英語）をご覧ください。

## インストール

```bash
pip install agentforge-oss
pip install privateaistack
pip install modelswapbench
pip install openontologylite
pip install agentpolicypack
pip install aiauditlog
pip install aimeter-oss
pip install ai-infrastructure-suite
```

`ai-infrastructure-suite` は `ai-suite` インストーラと互換性診断を提供します。各プロジェクトは引き続き単独でインストール・利用できます。

## これは何ではないか

Linux of AI は、基盤モデルでも、ホスト型 AI サービスでも、コンプライアンス認証でも、法的な保証でもありません。高リスクなワークフローでの人によるレビューの代わりにはならず、モデル移行が自動的に安全であることの証明でもありません。

## さらに詳しく（英語）

- [エコシステム概要](README.md#ecosystem-at-a-glance)：パッケージごとのカード。能力スコアは公開ドキュメントに基づく定性的な評価であり、ベンチマークの実行結果でもコンプライアンス認証でもありません。
- [ミッション](README.md#the-mission)、[解決する課題](README.md#the-problem)、[アーキテクチャ](README.md#architecture)
- [Start Here ガイド](docs/start-here.md)と[ベンダー離脱デモ](examples/vendor-exit-demo/)
- [設計ドキュメント](docs/)

## セキュリティ

公開済みのセキュリティアドバイザリ：

| プロジェクト | アドバイザリ | 影響を受けるバージョン | 修正バージョン |
|---|---|---|---|
| AgentForge | [GHSA-r9m2-584h-q5c5](https://github.com/sekacorn/AgentForge/security/advisories/GHSA-r9m2-584h-q5c5)：認証情報が例外メッセージ、トレースバック、ログに漏れる可能性 | `agentforge-oss <= 0.5.5` | `0.5.6` |
| ModelSwapBench | [GHSA-gqgx-c3hr-wrm5](https://github.com/sekacorn/ModelSwapBench/security/advisories/GHSA-gqgx-c3hr-wrm5)：モデルの `base_url` に含まれる認証情報が実行成果物とログに書き込まれた | `modelswapbench <= 0.1.0b4` | `0.1.0b5` |
| PrivateAIStack | [GHSA-mhfj-hqw5-84h5](https://github.com/sekacorn/PrivateAIStack/security/advisories/GHSA-mhfj-hqw5-84h5)：URL 設定が認証情報を受け付け、INFO ログに出る可能性 | `privateaistack <= 0.2.0b2` | `0.2.0b3` |

脆弱性の報告は、該当リポジトリの Security タブにある **Report a vulnerability**（GitHub の非公開脆弱性報告）をご利用ください。公開 issue は使わないでください。詳しくは [SECURITY.md](SECURITY.md) をご覧ください。

## ライセンス

Linux of AI エコシステムのすべてのプロジェクトは、リポジトリで別途明記されていない限り **Apache License 2.0** です。
