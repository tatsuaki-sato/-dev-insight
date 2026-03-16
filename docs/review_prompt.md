# dev-insight レビュー依頼

以下の要件定義（`requirements.md`）をレビューしてください。

## プロジェクト概要

**dev-insight** は、30人規模の開発チームの開発プロセスを可視化するダッシュボードです。
AI ツール（Claude Code / Devin）の活用状況から、テスト・セキュリティ・コスト・開発者体験まで、チームで可視化できるデータを全て収集し、改善アクションにつなげることが目的です。

## 現在の構成

A-J の10カテゴリに分類し、各カテゴリに統一フォーマット（指標 / 何がわかるか / 計測方法 / データソース / 推奨基準）で指標を定義しています。

| カテゴリ | 背景フレームワーク |
|---|---|
| A. AI活用 | DX社 AI Impact Framework / AI-DLC / Vibe Coding / Agentic Engineering / LLMOps |
| B. 開発フロー | DORA メトリクス |
| C. ハーネス + AI Eval | ISTQB / OpenAI Harness Engineering / OpenAI Evals |
| D. ドキュメント健全性 | Docs-as-Code / Documentation Drift / SDD (API-First) |
| E. プロジェクト健全性 | Kanban フローメトリクス / Lean / Value Stream Management |
| F. セキュリティ | OWASP DevSecOps / Shift-Left / SBOM / SLSA |
| G. 開発者体験 | SPACE / DX Core 4 / 認知負荷 / Team Topologies |
| H. コスト最適化 | FinOps Foundation / AI FinOps |
| I. プラットフォームエンジニアリング | Platform Engineering / IDP / Scorecards |
| J. 開発プラクティス (xDD) | TDD / BDD / DDD / SDD |

## レビュー観点

以下の観点で分析してください：

1. **網羅性** — 抜けているカテゴリや指標はないか？AI駆動時代に見落としている概念はないか？
2. **各指標の妥当性** — 定義が曖昧な指標、計測が現実的でない指標はないか？
3. **優先度** — フェーズ1-4の分け方は妥当か？もっと早くやるべきもの、後回しでいいものはないか？
4. **フレームワーク参照** — 根拠が弱い指標はないか？追加すべき公式情報源や研究はあるか？
5. **実現可能性** — 30人チームで現実的に運用できるか？過剰な指標はないか？
6. **独自の提案** — あなたが追加すべきと思うカテゴリ・指標・フレームワークがあれば提案してください。

## 要件定義本文

以下が `requirements.md` の全文です：

---

