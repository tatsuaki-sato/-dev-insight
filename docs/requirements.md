# dev-insight — 要件定義

## 方針

- **全部取る** — チームで可視化できるデータは全て収集する（表示は別判断）
- **対象AIツール** — Claude Code + Devin
- **段階的に作る** — まず取れるものから作り、あとから追加する

---

## A. AI活用

### 背景

DX社の AI Impact Measurement Framework が業界標準。Utilization / Impact / Cost の3軸で測定を推奨。[getdx.com](https://getdx.com/research/measuring-ai-coding-tools/)。2025年時点で開発者の84%がAIツール利用または利用予定、日次利用率51%（Stack Overflow 2025）。ただし複雑タスクでは19%のパフォーマンス低下も報告（"Productivity Paradox", METR 2025）。

関連フレームワーク: **AI-DLC**（AWS体系化。データドリフト・モデルドリフトの継続監視が必須）[Palo Alto Networks](https://www.paloaltonetworks.com/cyberpedia/ai-development-lifecycle) / **Vibe Coding**（Karpathy 2025提唱。AI生成コードの約半数に既知脆弱性）[Wikipedia](https://en.wikipedia.org/wiki/Vibe_coding) / **Agentic Engineering**（2026年にAIエージェントが自律的に開発全工程を実行する予測）[dev.to](https://dev.to/) / **LLMOps**（プロンプトのバージョン管理・非決定的出力管理・推論コスト制御。MLOps の拡張）[valuecoders.com](https://www.valuecoders.com/)

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| AI ツール採用率 | チーム内の浸透度 | ユーザー数 / 全開発者数 | CC/Devin ログ | — |
| コード生存率 | AI生成コードの品質 | 30日後にコードベースに残っている割合 | Git log + AI検出タグ | 高いほど良い（GitClear提唱） |
| AI支援コミット率 | どの程度AIがコードに関与しているか | Git commit からAI支援を自動検出 | Git log | — |
| 手戻り率（rework tax） | AI出力の実用性 | AI生成→即書き直しの割合 | Git churn分析 | 低いほど良い |
| トークンコスト | AI利用のコスト効率 | セッション別トークン消費量 | CC トランスクリプト / Devin API | H.コストと連携 |
| Vibe Coding 率 | AI主導の開発割合 | AI主導でコードが生成されたセッション比率 | CC/Devin セッション分析 | — |
| AI 自律度 | エージェントの成熟度 | 人間介入なしで完了したタスクの割合 | エージェントログ | — |
| プロンプト管理率 | LLMOps の成熟度 | プロンプトがGit管理されている割合 | リポジトリ分析 | 100% |
| AI生成コード脆弱性率 | Vibe Coding のリスク | AI生成コード内のセキュリティ問題数 | SAST + AI検出タグ | 0 |

CC トランスクリプト: `~/.claude/projects/<cwd>/<session>.jsonl` [Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code/hooks) / Devin: Session Insights API + Enterprise API [Devin Docs](https://docs.devin.ai/api-reference/overview)

---

## B. 開発フロー

### 背景

**DORA**（Google Cloud 運営）が業界標準。2014年から State of DevOps Report を毎年発行。2024年に5つ目の指標「Reliability」追加。[dora.dev](https://dora.dev/), [getdx.com](https://getdx.com/research/dora-metrics/)

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| デプロイ頻度 | リリースの俊敏性 | 本番デプロイ回数/期間 | CI/CD パイプライン | Elite: 日次〜オンデマンド |
| 変更リードタイム | 着手→本番の速さ | コミット→デプロイの経過時間 | Git log + CI | Elite: < 1日 |
| 変更失敗率 | リリースの安定性 | 障害を引き起こしたデプロイの割合 | CI + インシデント管理 | Elite: < 15% |
| 復旧時間（MTTR） | 障害対応力 | 障害検知→復旧の時間 | インシデント管理 | Elite: < 1時間 |
| コードチャーン | コード品質の代理指標 | 書いたコードがすぐ修正される率 | Git log | 低いほど良い（GitClear） |
| バスファクター | 属人化リスク | ファイル別コミッタ数 | Git log | ≥ 2人/ファイル |
| PRレビュー時間 | レビュープロセス効率 | PR作成→レビュー完了の時間 | GitHub API | Elite: < 3時間（LinearB） |

---

## C. ハーネス（テスト）+ AI Eval

### 背景

**ISTQB** がテスト品質の国際基準。[istqb.org](https://www.istqb.org/)。**OpenAI Harness Engineering**（2025年8月開始）は、AIエージェントが自律的にコード生成・管理する新パラダイム。5ヶ月で100万行以上を自律生成。エンジニアの役割を「コーダー」から「AIハーネス（制約・ガイドレール）の設計者」に再定義。[openai.com](https://openai.com/), [InfoQ](https://www.infoq.com/)。**OpenAI Evals** = AIのユニットテスト。LLM出力を定量的・再現可能に評価。[OpenAI Evals](https://github.com/openai/evals)

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| コードカバレッジ | テストの網羅性 | 実行されたコード行の割合 | CI カバレッジレポート | ≥ 80% |
| テスト/コード比率 | テスト投資量 | テストコード行数 / 実装コード行数 | 静的解析 | — |
| Flakyテスト率 | CI の信頼性 | 同一コードで結果が変わるテストの割合 | CI 実行履歴 | 0% |
| テスト種別バランス | テスト戦略の健全性 | unit / integration / e2e の比率 | テストファイル分類 | unit > integration > e2e（Fowler Pyramid） |
| 新規コードカバレッジ | 新規コードの品質基準 | 新規追加コードに対するカバレッジ | CI + diff 解析 | ≥ 既存カバレッジ |
| AI Eval スコア | AI出力の品質 | Eval セットに対する合格率 | OpenAI Evals API | タスク依存 |
| AI Eval 回帰率 | プロンプト変更の安全性 | 変更後に既存Evalが失敗した割合 | Eval パイプライン | 0% |

---

## D. ドキュメント健全性

### 背景

**Docs-as-Code** — ドキュメントをコードと同原則で管理（Markdown + Git + CI/CD）。[xenoss.io](https://xenoss.io/blog/docs-as-code)。**Documentation Drift** = コードとドキュメントの乖離現象。[gaudion.dev](https://www.gaudion.dev/blog/documentation-drift)。SDD（API-First）の仕様-実装乖離もここで管理。[swagger.io](https://swagger.io/), [Specmatic](https://specmatic.io/)

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| コード-ドキュメント更新日差 | ドキュメントの鮮度 | 関連するコードとドキュメントの最終更新日の差 | Git log | ≤ 90日 |
| PR内ドキュメント更新率 | 開発プロセスへの組み込み度 | コード変更PRにドキュメント変更が含まれる割合 | GitHub API | — |
| API仕様カバレッジ | API-First の浸透度 | OpenAPI 仕様が定義済みのエンドポイント割合 | OpenAPI diff | 100% |
| 仕様-実装乖離率 | 仕様とコードのずれ | Contract Testing の失敗率 | Specmatic / Pact | 0% |
| 壊れたリンク数 | ドキュメント品質 | CI でのリンクチェック結果 | CI パイプライン | 0 |
| 仕様ファースト率 | SDD 実践度 | 仕様がコードより先にコミットされた割合 | Git log | — |

---

## E. プロジェクト健全性

### 背景

**Kanban フローメトリクス**（Pro Kanban Org）が4つのコア指標を定義。[prokanban.org](https://prokanban.org/)。**Lean Software Development** 7原則（Poppendieck）。**Value Stream Management（VSM）** — 技術指標とビジネスKPI（顧客満足度、売上インパクト）を結びつけるフレームワーク。2025年にはデジタル変革リーダーの大半が採用予測。[Broadcom](https://www.broadcom.com/)

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| サイクルタイム | 着手→完了の速さ | タスク開始→完了の経過時間 | プロジェクト管理ツール | Elite: < 7日（LinearB） |
| WIP（仕掛中） | 並行作業の負荷 | 開始済み・未完了のアイテム数 | プロジェクト管理ツール | WIP制限を設定 |
| 工程別滞留時間 | ボトルネック箇所 | 各ステータスでの平均滞留時間 | ステータス遷移ログ | — |
| スループット | チームの処理能力 | 完了アイテム数 / 期間 | プロジェクト管理ツール | — |
| ワークアイテム年齢 | 停滞タスクの検出 | 開始済み・未完了の経過時間 | プロジェクト管理ツール | — |

---

## F. セキュリティ・品質ゲート

### 背景

**OWASP DevSecOps Guideline** — セキュアパイプラインのベストプラクティス。[owasp.org](https://owasp.org/www-project-devsecops-guideline/)。**Shift-Left Security** — セキュリティテストを早期に組み込む原則。**OWASP SAMM** — セキュリティ成熟度モデル。[owaspsamm.org](https://owaspsamm.org/)。**SBOM** — 構成部品一覧表。2025年に重要インフラの60%で義務化（米国大統領令14028 / EU Cyber Resilience Act）。[CISA](https://www.cisa.gov/sbom)。**SLSA** — Google発のサプライチェーンセキュリティ、Level 0-4 の段階的成熟度モデル。[slsa.dev](https://slsa.dev/)

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| 脆弱性検出数（深刻度別） | セキュリティリスクの量 | SAST/DAST/SCA のスキャン結果 | Snyk / Dependabot / SonarQube | Critical = 0 |
| 脆弱性修正時間（MTTR） | セキュリティ対応速度 | 検出→修正の経過時間 | セキュリティツール + Git | — |
| セキュリティテストカバレッジ | スキャン網羅性 | スキャン対象コードの割合 | SonarQube / SAST | 100% |
| 変更失敗率（セキュリティ起因） | セキュリティ品質 | セキュリティ問題によるデプロイ失敗の割合 | CI ログ | 0% |
| コンプライアンススコア | ポリシー準拠度 | 定義済みポリシーへの適合率 | Snyk / Checkov / OPA | 100% |
| SBOM 生成率 | サプライチェーン可視性 | SBOM が生成されているリポジトリの割合 | CI パイプライン（Syft等） | 100% |
| SBOM 完全性スコア | SBOM の品質 | 必須フィールドが全て埋まっている割合 | SBOM 検証ツール | 100% |
| SLSA レベル | ビルドパイプラインの成熟度 | SLSA フレームワークの達成レベル | CI パイプライン | ≥ Level 2 |

Shift-Left 実装: pre-commit（gitleaks, ESLint）→ build（SonarQube, OWASP Dependency-Check, Syft）→ test（OWASP ZAP, Checkov）→ deploy（OPA）

---

## G. 開発者体験（Developer Experience）

### 背景

**SPACE フレームワーク**（Microsoft Research / GitHub / Univ. of Victoria, 2021）— Satisfaction / Performance / Activity / Communication / Efficiency の5軸。[ACM Queue](https://queue.acm.org/detail.cfm?id=3454124)。**DX Core 4** — speed / effectiveness / quality / impact。[getdx.com](https://getdx.com/research/measuring-developer-productivity-with-the-dx-core-4/)。**認知負荷** — 過大な認知負荷はエラー・バーンアウトの原因。**Team Topologies**（Skelton & Pais, 2019, 2nd ed. 2025）は認知負荷を設計原則の中核に据え、4チームタイプ（stream-aligned / platform / enabling / complicated-subsystem）と3インタラクションモードを定義。[teamtopologies.com](https://teamtopologies.com/)

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| 開発者満足度 | チームの健全性 | 四半期アンケート（5段階） | アンケート | — |
| ビルド待ち時間 | 開発フロー効率 | CI ジョブの待機→完了時間 | CI ログ | — |
| CI 成功率 | パイプラインの安定性 | 成功ビルド / 全ビルド | CI ログ | ≥ 95% |
| フォーカスタイム率 | 中断なき作業時間 | 2時間以上連続作業できた時間の割合 | カレンダー / Slack | — |
| レビュー待ち時間 | コラボレーション効率 | PR作成→最初のレビューまでの時間 | GitHub API | — |
| 認知負荷スコア | 精神的負荷の度合い | アンケート（理解時間、コンテキストスイッチ頻度） | アンケート | — |
| チームトポロジー整合度 | 組織設計の健全性 | チーム構造 vs サービス境界の一致度 | Git log + 組織データ | — |
| 離職率 | 長期的な組織健全性 | 期間内退職者数 / 全開発者数 | HR データ | — |

---

## H. コスト最適化

### 背景

**FinOps Foundation**（Linux Foundation 傘下）— Inform → Optimize → Operate の3フェーズ。[finops.org](https://www.finops.org/)。**AI FinOps** — トークン課金・GPU利用率など従来IaaSと異なるAI特有のコスト管理が2025年のトレンド。[Forbes, 2025]

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| AI利用コスト合計 | AI投資の全体像 | CC + Devin の月間コスト合計 | CC トランスクリプト + Devin API | — |
| 推論コスト（1回あたり） | モデル効率 | 1セッションあたりの平均コスト | CC/Devin ログ | — |
| トークンコスト効率 | プロンプト最適化余地 | 同一タスクのトークン消費量推移 | CC トランスクリプト | — |
| CI 実行コスト | パイプラインコスト | GitHub Actions の月間実行分数 | GitHub API | — |
| クラウドコスト全体 | インフラ全体のコスト | インフラ + AI + CI の月間総額 | GCP/AWS Billing API | — |
| AI ROI | AI投資の回収率 | AI投資額 vs 生産性向上分 | 複合データ | — |

---

## I. プラットフォームエンジニアリング

### 背景

**Platform Engineering** — セルフサービス基盤の構築・運用。Gartner は2026年に大規模組織の80%が採用と予測。[Gartner](https://www.gartner.com/en/articles/what-is-platform-engineering)。**IDP（Internal Developer Portal）** — 開発者向けワンストップショップ。代表ツール: Backstage, Port, Cortex。[backstage.io](https://backstage.io/)。**Scorecards** — サービスの品質・成熟度を定量評価。A-J の全指標を「サービス/チーム単位のスコア」に統合する基盤。[Harness IDP](https://developer.harness.io/docs/internal-developer-portal/scorecards/)

dev-insight 自体が IDP の一機能として位置づけられる。

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| サービス成熟度スコア | 組織標準への準拠度 | Scorecard ルールの合格率 | IDP（Backstage / Port） | — |
| プラットフォーム採用率 | セルフサービスの浸透度 | IDP 利用ユーザー数 / 全開発者数 | IDP 利用ログ | — |
| セルフサービス率 | Ops 依存度 | Ops 依頼なしで完了した作業の割合 | チケットデータ | — |
| サービスカタログ網羅率 | 可視性の網羅度 | カタログ登録サービス / 全サービス | IDP | 100% |
| オーナーシップ率 | 孤児サービスのリスク | オーナー設定済みサービスの割合 | IDP | 100% |

Scorecard ルール例: テストカバレッジ ≥ 80%（C連携）/ ドキュメント更新日 ≤ 90日（D連携）/ 脆弱性 Critical = 0（F連携）/ オーナー設定済み（I）

---

## J. 開発プラクティス（xDD）

### 背景

TDD / BDD / DDD / SDD の**採用度合いと健全性**を定量的に把握する。参考: TDD実践チームは欠陥が最大40%減少（Software Testing Magazine）。Kent Beck "Test Driven Development" (2002) / Dan North & [cucumber.io](https://cucumber.io/) / Eric Evans "Domain-Driven Design" (2003), [Martin Fowler: BoundedContext](https://martinfowler.com/bliki/BoundedContext.html)

### 指標

| 指標 | 何がわかるか | 計測方法 | データソース | 推奨基準 |
|---|---|---|---|---|
| テストファースト率（TDD） | TDD の実践度 | テストがコードより先にコミットされた割合 | Git log（コミット順序分析） | — |
| 欠陥密度（TDD） | TDD の効果 | TDD実践コード vs 非TDDの本番バグ発生率 | バグトラッカー + Git blame | — |
| Gherkin カバレッジ（BDD） | BDD の網羅性 | ストーリーに対するGherkinシナリオの網羅率 | Cucumber / SpecFlow レポート | — |
| シナリオ自動化率（BDD） | BDD の実行レベル | 自動テスト化されたシナリオの割合 | CI レポート | 100% |
| Living Documentation 鮮度（BDD） | 仕様の同期度 | 自動生成ドキュメントとコードの同期度 | CI パイプライン | — |
| Bounded Context 結合度（DDD） | アーキテクチャ品質 | コンテキスト間の依存関係数 | 静的解析（import/依存分析） | 低いほど良い |
| コンテキスト内凝集度（DDD） | モジュール設計品質 | コンテキスト内コードの関連度 | 静的解析 | 高いほど良い |
| チーム-コンテキスト整合（DDD） | Conway's Lawとの整合 | チーム構造とBounded Contextの一致度 | Git log + 組織データ | — |
| 循環的複雑度 | コード保守性 | 関数/クラス単位の複雑度 | SonarQube 等 | — |

SDD（API-First）の指標はカテゴリ D に統合。

---

## 優先度

| フェーズ | カテゴリ | 理由 |
|---|---|---|
| **1** | A. AI活用 | トランスクリプト + Devin API ですぐ取れる |
| **1** | B. 開発フロー | git log だけで取れるものが多い |
| **2** | C. ハーネス + AI Eval | CI/CD連携 + Eval パイプライン構築 |
| **2** | F. セキュリティ | CI連携で同時にやれる |
| **2** | J. xDD（TDD部分） | Git log 分析でテストファースト率が取れる |
| **3** | D. ドキュメント | 静的解析 + OpenAPI diff |
| **3** | G. 開発者体験 | アンケート設計・ツール連携が必要 |
| **3** | J. xDD（BDD/DDD部分） | Cucumber連携 + 静的解析が必要 |
| **4** | E. プロジェクト健全性 | タスク管理ツール連携が必要 |
| **4** | H. コスト最適化 | クラウド課金API連携が必要 |
| **4** | I. プラットフォーム | A-J の指標を統合する層 |
