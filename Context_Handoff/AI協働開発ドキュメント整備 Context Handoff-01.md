# Context Handoff

## 1. Handoff 基本情報

| 項目 | 内容 |
|---|---|
| Project Name | AI協働開発の関連ドキュメントの整備 |
| Project ID | 未設定 |
| Handoff Version | v0.1 |
| Created | 2026-09-06 |
| Current Phase | 共通基盤ドキュメント整備 |
| Current Focus | P0テンプレート整備完了 → P1 MVP開発テンプレート整備への移行 |
| Status | Latest |

---

# 2. Current Objective

AIとの壁打ちによる個人アプリ・小規模システム開発について、

**最初から完璧な企画・要件・設計を作り込まず、MVPで素早く価値検証し、学習結果から本番化するための標準開発プロセスとドキュメント体系を整備する。**

特に、

- AIによる質問範囲の無秩序な拡大
- 過剰設計
- 過去判断の再議論
- チャット移行によるコンテキスト喪失
- 要件・設計・実装の仕様ドリフト

を防ぐことを重視している。

---

# 3. Completed This Session

今回までに以下を実施・完了した。

## 3.1 AI協働開発 基本運用プロセス

GrillMe形式で合計35問のヒアリングを実施し、開発全体の基本ルールを確定した。

主な対象：

- 開発思想
- MVPの位置付け
- GrillMe運用
- Exit Criteria
- YAGNI
- MVP → Trial → Production の流れ
- Decision / Change管理
- Source of Truth
- Fast Track
- Git・復旧ポイント
- トレーサビリティ
- Context Handoff

---

## 3.2 ドキュメント体系・優先順位

AI協働開発で必要となるドキュメントをP0 / P1 / P2に分類した。

### P0：共通基盤

- AI Collaborative Development Standard
- Project Overview
- GrillMe Template
- Context Handoff
- Decision Log

### P1：MVP開発

- MVP Requirements
- MVP Design
- Test & Validation
- Trial & Feedback
- Change Log
- Production Requirements
- Production Design

### P2：必要時

- Traceability Matrix
- Risk Register
- Release Checklist
- Fast Track Change Sheet
- Technical Debt Log
- Operations / Maintenance Guide

---

## 3.3 Project Overview Template v0.1 日本語版

20問のGrillMeを実施し、テンプレートを作成済み。

位置付け：

**プロジェクトの現在地を把握するコックピット**

主な構成：

- プロジェクト基本情報
- Purpose / Target User / Value Proposition
- Current Status
- Success Criteria
- In Scope / Out of Scope / Later
- Now / Later / Not Now
- Key Decisions
- Assumptions
- Constraints
- Risks
- Known Issues
- Phase Progress
- Next Action / Done When
- Document Index

---

## 3.4 GrillMe Template v0.1 日本語版

15問のGrillMeを実施し、テンプレートを作成済み。

位置付け：

**限られた質問数で必要な意思決定だけを行い、質問拡散を防ぐ進行制御テンプレート**

主なルール：

- Objective / Scope / Out of Scopeを開始前に定義
- Exit Criteriaを開始前に定義
- Question Limitを開始前に設定
- 原則3択、必要時のみ4択
- 推奨案を必ず提示
- 推奨理由・判断軸も提示
- Now / Later / Not Now
- Exit Criteria達成時点で終了
- 質問上限到達時は自動延長しない
- Scope外論点は現在のGrillMeへ持ち込まない
- 質問計画はScope内で動的変更可能

---

## 3.5 Context Handoff Template v0.1 日本語版

15問のGrillMeを実施し、テンプレートを作成済み。

位置付け：

**次のAIセッションが迷わず作業を再開するための再開装置**

主な構成：

- Current Objective
- Completed This Session
- Current State
- Confirmed Decisions
- Do Not Reconsider
- Now / Later / Not Now
- Scope Status
- Assumptions / Constraints
- Implementation / Verification State
- Current Risks / Known Issues
- Reference Documents
- Read First / Then Do
- Next Action / Done When
- Restart Check

---

## 3.6 Decision Log Template v0.1 日本語版

15問のGrillMeを実施し、テンプレートを作成済み。

位置付け：

**重要判断について「何を決めたか」ではなく「なぜそう決めたか」を再利用するための記録**

確定した主な構造：

- `DEC-xxx` の一意ID
- Status
  - Proposed
  - Accepted
  - Superseded
  - Revisit Needed
- Category
- Impact Area
- Decision Maker
- Context
- Options
- Decision
- Reason
- Trade-offs
- Revisit Condition
- Revisit Action
- Related Items
- Superseded / Replaces

古いDecisionは削除せず、後続Decisionに置換されたことを明示する。

---

# 4. Current State

## 4.1 Current Phase

**共通基盤ドキュメント整備**

## 4.2 Current Focus

P0の主要テンプレート整備が完了したため、次は **P1：MVP開発テンプレート群** の設計へ移行する段階。

## 4.3 Phase Status

**In Progress**

## 4.4 State Summary

AI協働開発の基本思想・標準プロセスと、P0の主要ドキュメント群は一通り設計済み。

現在作成済み：

- AI協働開発 基本運用プロセス
- AI協働開発 ドキュメント体系・優先度一覧
- Project Overview Template v0.1
- GrillMe Template v0.1
- Context Handoff Template v0.1
- Decision Log Template v0.1

次は、実際のMVP開発を回すためのP1テンプレートへ進む。

---

# 5. Confirmed Decisions

| Decision | 確定事項 |
|---|---|
| 開発標準 | 原則従うデフォルト標準。逸脱時は理由を明示する |
| 対象 | 初版は個人開発・小規模ツール中心 |
| MVP | 「動く最小版」ではなく、価値仮説を検証できる最小構成 |
| MVP優先軸 | ユーザー価値 × 不確実性 |
| Scope | In Scope / Out of Scope / Later を明示 |
| 未決事項 | Now / Later / Not Now |
| フェーズ終了 | Exit Criteriaを満たした時点 |
| GrillMe | 原則3択＋必要時4択、必ず推奨案を提示 |
| 質問順 | 影響度 → 不確実性 → 依存関係 → 今決める必要性 |
| YAGNI | 必要性未確認の機能・抽象化・拡張性を追加しない |
| AI権限 | リスクは指摘するが、勝手にスコープへ追加しない |
| 文書管理 | 正式ドキュメントをSource of Truthとする |
| Decision | 重要判断のみDecision Logへ残す |
| Change | Decision LogとChange Logを分離する |
| 実装 | 小さい単位で実装 → 確認 → 修正 → 次へ |
| テスト | リスクベース。重要ロジックは自動テスト優先 |
| Context | チャット移行時・フェーズ終了時にHandoffを作成 |

---

# 6. Do Not Reconsider

| ID | 再検討しない事項 | 再検討してよい条件 |
|---|---|---|
| DNR-001 | GrillMeは原則択一式＋推奨案付きとする | 実運用で重大な欠点が確認された場合 |
| DNR-002 | 質問数消化ではなくExit Criteria達成を目的とする | 基本思想自体を変更する場合 |
| DNR-003 | 未決事項はNow / Later / Not Nowで管理する | 実運用で分類不足が確認された場合 |
| DNR-004 | Project Overviewは「コックピット」とする | 使用結果から役割不整合が確認された場合 |
| DNR-005 | Context Handoffは会話要約ではなく再開用文書とする | 再開運用そのものを変更する場合 |
| DNR-006 | Decision Logは重要判断のみを対象とする | 記録漏れが重大問題になると判明した場合 |
| DNR-007 | 文書体系にもYAGNIを適用する | 実運用で必須文書不足が確認された場合 |

---

# 7. Open Items

## 7.1 Now

### OPN-001
**P1のどのテンプレートから整備するか。**

推奨順はドキュメント体系で定義済み：

1. MVP Requirements Template
2. MVP Design Template
3. Test & Validation Template
4. Trial & Feedback Template

最優先候補は **MVP Requirements Template v0.1**。

---

## 7.2 Later

- Change Log Template
- Production Requirements Template
- Production Design Template
- Traceability Matrix
- Release Checklist
- Risk Register
- Fast Track Change Sheet
- Technical Debt Log
- Operations / Maintenance Guide

P1/P2の優先順位に従って順次整備する。

---

## 7.3 Not Now

- 大規模チーム向けプロセス
- 厳格な承認フロー
- 全要件の完全トレーサビリティ
- 全ドキュメントの事前整備

初版は個人・小規模開発を対象とするため、現時点では扱わない。

---

# 8. Scope Status

## In Scope

- AI協働開発の標準プロセス
- 個人開発・小規模ツール
- MVP中心の開発
- AIヒアリング標準
- プロジェクト状態管理
- Context Handoff
- Decision管理
- MVP開発用テンプレート整備

## Out of Scope

- 大規模組織向け開発ガバナンス
- 複雑な承認ワークフロー
- エンタープライズ向け完全トレーサビリティ
- 全テンプレートの同時作成

## Later

- 小規模チーム向け拡張
- P2ドキュメント
- 実運用結果を踏まえたテンプレートv0.2

---

# 9. Assumptions

| ID | 前提 | 現在の影響 | 再検討条件 |
|---|---|---|---|
| ASM-001 | 初版は個人開発・小規模ツール中心 | 文書を軽量化している | チーム開発へ適用するとき |
| ASM-002 | Markdownを主要フォーマットとする | テンプレートを再利用しやすくしている | 他形式での管理が必要になった場合 |
| ASM-003 | AIとユーザーの対話を意思決定の中心とする | GrillMeを主要手法としている | 実運用で別方式が有効と判明した場合 |

---

# 10. Constraints

| ID | 制約 | 影響 |
|---|---|---|
| CON-001 | 文書作成そのものを目的化しない | YAGNIを文書体系にも適用する |
| CON-002 | AIは重要判断を単独確定しない | ユーザー承認が必要 |
| CON-003 | 質問範囲を無秩序に拡張しない | Scope外論点はLater等へ退避 |
| CON-004 | Project Overview / Handoffを肥大化させない | 詳細は専用文書へ分離 |

---

# 11. Implementation State

本プロジェクトは**ドキュメント設計プロジェクト**のため、アプリ実装は現時点の対象外。

| 対象 | 状態 |
|---|---|
| AI協働開発 基本運用プロセス | Draft completed |
| Project Overview Template | Completed v0.1 |
| GrillMe Template | Completed v0.1 |
| Context Handoff Template | Completed v0.1 |
| Decision Log Template | Completed v0.1 |
| MVP Requirements Template | Not Started |
| MVP Design Template | Not Started |
| Test & Validation Template | Not Started |
| Trial & Feedback Template | Not Started |

---

# 12. Verification State

現時点ではテンプレート設計完了まで。

**実プロジェクトへの適用検証は未実施。**

今後、実際のアプリ開発で使用し、

- 項目過多
- 項目不足
- AIの誤解
- 文書間重複
- 更新負荷
- 実際に使われない項目

を確認してv0.2へ改善する方針。ドキュメント体系自体もMVPとして整備する方針が定義済み。

---

# 13. Current Risks

### RSK-001：文書体系の過剰設計

**Impact:** 文書作成・更新コストが開発そのものを上回る可能性。

**Response:** YAGNIを適用し、P2文書は必要になってから作る。

### RSK-002：テンプレート間の情報重複

**Impact:** Source of Truthが曖昧になる可能性。

**Response:** 各文書の役割を分離し、詳細情報を重複保持しない。

### RSK-003：実運用未検証

**Impact:** テンプレートとして理論上は整っていても、実際には重い可能性。

**Response:** v0.1を実プロジェクトへ適用後、v0.2で削減・修正する。

---

# 14. Known Issues

現時点で作業継続を阻害するKnown Issueはなし。

---

# 15. Reference Documents / Files

| Priority | Document | Role |
|---|---|---|
| 1 | AI協働開発 ドキュメント体系・優先度一覧 | 次に整備する文書と全体体系の確認 |
| 2 | GrillMe Template v0.1 日本語版 | 次テンプレート設計時のヒアリング標準 |
| 3 | Project Overview Template v0.1 日本語版 | プロジェクト状態管理ルール |
| 4 | Context Handoff Template v0.1 日本語版 | 次会話への引き継ぎ標準 |
| 5 | Decision Log Template v0.1 日本語版 | 重要意思決定管理 |

参照資料：  
AI協働開発 ドキュメント体系・優先度一覧
GrillMe Template
Project Overview Template
Context Handoff Template

---

# 16. Read First

次の会話では以下の順で確認する。

1. **本Context Handoff**
2. **AI協働開発 ドキュメント体系・優先度一覧**
3. **GrillMe Template v0.1 日本語版**
4. 必要に応じて既存P0テンプレート

---

# 17. Then Do

**P1の最優先文書である `MVP Requirements Template v0.1` の設計に着手する。**

GrillMe Templateに従い、

1. まず質問上限を決定
2. Objective / Scope / Out of Scope / Exit Criteriaを定義
3. 択一式＋推奨案でヒアリング
4. Exit Criteria達成後にテンプレート化

の順で進める。

---

# 18. Next Action / Done When

## Next Action

**MVP Requirements Template v0.1 の設計GrillMeを開始する。**

## Done When

- MVP Requirementsの役割が明確
- 必須項目 / 任意項目が確定
- MVP Value Hypothesisとの関係が定義済み
- In Scope / Out of Scope / Laterの管理方法が確定
- Functional / Critical Non-functional Requirementsの粒度が確定
- Requirement IDルールが確定
- Exit Criteriaが定義済み
- その決定を反映した日本語版Template v0.1を作成可能

---

# 19. Restart Check

次セッション開始時に以下を確認する。

- [ ] このHandoffを最新版として参照した
- [ ] P0主要テンプレートが作成済みであることを把握した
- [ ] 現在はP0 → P1への移行段階と理解した
- [ ] 次の対象がMVP Requirements Templateであることを確認した
- [ ] GrillMe Templateの質問ルールを確認した
- [ ] Do Not Reconsiderを把握した
- [ ] P2文書へスコープを広げない
- [ ] Next Action / Done Whenを確認した

---

# 20. Source of Truth Rule

現在の優先順位：

1. 正式化された各テンプレート
2. AI協働開発 ドキュメント体系・優先度一覧
3. 本Context Handoff
4. 会話履歴

新しい会話では、過去の会話全文を再構築することよりも、**本Handoffと正式文書を基準に作業を再開すること**を優先する。

---

# 21. 次セッションへの重要メッセージ

このプロジェクトでは、

**「全部を先に作る」こと自体を避ける。**

現在のP0基盤は十分に整ったため、次は文書体系の議論をさらに広げるのではなく、

**実際にMVP開発を開始できる文書を順番に整備すること**

を優先する。

まず **MVP Requirements Template** から進める。