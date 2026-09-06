# AI協働開発 ドキュメント体系・優先度一覧

## 1. 目的

AIとの壁打ちによるアプリ・システム開発では、会話履歴だけに依存すると以下の問題が発生しやすい。

- 現在どのフェーズにいるのか分からなくなる
- 過去に決めたことを再度議論する
- AIが以前の判断と矛盾する提案をする
- 要件・設計・実装が徐々にズレる
- 新しいチャットへ移った際に前提が欠落する
- MVPと本番の境界が曖昧になる
- 「念のため」の検討が増え、過剰設計になる

そのため、本ドキュメント体系では、

**現在地・現在の正・判断理由・次アクション**

をAIと人間の双方が追跡できる状態を作る。

ただし、文書作成そのものを目的化しない。

YAGNIを文書管理にも適用し、必要になった時点で必要な文書だけ作成する。

---

# 2. 優先度定義

## P0：必須

AI協働開発を安定して回すための基盤。

原則として最初から整備する。

## P1：重要

開発がMVP設計・実装へ進む段階で必要になる。

P0整備後、順次作成する。

## P2：必要時

案件特性や規模に応じて作成する。

すべての案件で必須とはしない。

---

# 3. ドキュメント体系

| 優先度 | ドキュメント | 主目的 | 主な利用タイミング |
|---|---|---|---|
| P0 | AI Collaborative Development Standard | 開発全体の共通ルール | 常時 |
| P0 | Project Overview | プロジェクト全体像と現在地 | 常時 |
| P0 | GrillMe Template | AIヒアリングの暴走防止 | 企画・要件・設計 |
| P0 | Context Handoff | チャット・フェーズ間引き継ぎ | 会話移行・フェーズ終了 |
| P0 | Decision Log | 重要判断と理由を残す | 重要意思決定時 |
| P1 | MVP Requirements | MVPとして何を作るか | MVP要件定義 |
| P1 | MVP Design | MVPをどう作るか | MVP設計・実装 |
| P1 | Test & Validation Plan | 何をどう確認するか | テスト前 |
| P1 | Trial & Feedback Log | MVPから何を学んだか | トライアル |
| P1 | Change Log | 重要変更の履歴 | 変更発生時 |
| P1 | Production Requirements | 本番で何を追加・変更するか | 本番要件定義 |
| P1 | Production Design | 本番品質へどう強化するか | 本番設計 |
| P2 | Traceability Matrix | 要件・設計・テストの対応 | 複雑化した場合 |
| P2 | Risk Register | 重大リスク管理 | リスクが多い案件 |
| P2 | Release Checklist | リリース漏れ防止 | リリース |
| P2 | Fast Track Change Sheet | 小変更の影響判断 | 保守・改善 |
| P2 | Technical Debt Log | 意図的に残した負債管理 | 継続開発 |
| P2 | Operations / Maintenance Guide | 完成後の運用方法 | 本番運用 |

---

# 4. P0：最優先で整備するドキュメント

## P0-01. AI Collaborative Development Standard

### 目的

すべてのプロジェクトで共通する開発思想・プロセス・AI運用ルールを定義する。

今回作成した、

**「AI協働開発 基本運用プロセス」**

が該当する。

### 主な内容

- 基本思想
- MVPの定義
- YAGNI
- GrillMeルール
- フェーズ構成
- Exit Criteria
- AIとユーザーの権限
- 変更管理
- Source of Truth
- Context Handoff
- Fast Track

### 位置付け

プロジェクト固有文書ではなく、

**全プロジェクト共通の上位標準**

とする。

---

# P0-02. Project Overview Template

## 目的

プロジェクトの「今」を1ページで把握する。

AIが最初に読むプロジェクト固有文書とする。

## 主な項目

### Identity

- Project Name
- Project ID
- Version
- Last Updated

### Project Purpose

- 背景
- 解決したい課題
- 対象ユーザー
- 提供価値
- 成功条件

### Current Status

- 現在フェーズ
- フェーズ開始日
- 現在の状態
- 次のマイルストーン

### Scope

- In Scope
- Out of Scope
- Later

### Key Decisions

重要Decision Logへのリンクまたは要約。

### Open Items

- Now
- Later
- Not Now

### Current Risks

現在判断に影響する重大リスクのみ。

### Next Action

**次にやることを原則1つ明示する。**

### Document Index

- Requirements
- Design
- Test
- Decision Log
- Change Log
- Context Handoff
- その他

## 特徴

Project Overview自体を巨大化させない。

詳細は各文書へ分離し、

**Project Overview = コックピット**

として使う。

---

# P0-03. GrillMe Template

## 目的

AIによる質問の無秩序な拡散を防ぎ、必要な意思決定を効率よく行う。

## 主な項目

### GrillMe Objective

今回何を決めるためのヒアリングか。

### Scope

今回質問してよい範囲。

### Out of Scope

今回質問しない範囲。

### Exit Criteria

何が決まればヒアリングを終了できるか。

### Question Budget

原則30問以内。

### Priority Logic

質問順：

**意思決定への影響度 × 不確実性 × 依存関係**

### Question Format

原則：

- A
- B
- C

必要時のみD。

必ず、

**Recommended: X**

を提示する。

### Decision Capture

各回答後、

- Confirmed
- Now
- Later
- Not Now

へ分類する。

### Stop Rule

Exit Criteriaを満たしたら、残り質問数に関係なく終了する。

---

# P0-04. Context Handoff Template

## 目的

チャット変更・フェーズ変更時のコンテキスト喪失を防止する。

## 主な項目

### Project

- Project Name
- Current Phase
- Date

### Current Objective

現在何をしようとしているか。

### Completed

今回完了した内容。

### Confirmed Decisions

確定事項。

### Open Items

- Now
- Later
- Not Now

### Out of Scope

明示的に除外した事項。

### Key Constraints

技術・環境・運用上の制約。

### Important Decision Log

特に次チャットで知る必要がある判断。

### Files / Documents

現在参照すべき正式文書。

### Current Implementation State

実装済み範囲。

### Verification State

どこまでテスト済みか。

### Next Action

次に行う作業。

### Do Not Reconsider

特別な理由がない限り再議論しない確定事項。

この項目はAIとの長期開発で特に有効。

---

# P0-05. Decision Log Template

## 目的

「何を決めたか」だけではなく、

**なぜそう決めたか**

を保存する。

## 対象

すべての判断ではなく重要判断のみ。

### 記録対象例

- 技術選定
- アーキテクチャ
- MVPスコープ
- 主要要件
- 主要設計
- 標準プロセスからの逸脱
- 大きなトレードオフ

## 推奨フォーマット

### DEC-XXX

**Date**

**Decision**

何を決めたか。

**Context**

何が問題だったか。

**Options**

検討した選択肢。

**Selected**

採用案。

**Reason**

判断理由。

**Trade-offs**

失ったもの・受け入れたリスク。

**Revisit Condition**

どの条件になったら再検討するか。

---

# 5. P1：MVP開発で整備するドキュメント

# P1-01. MVP Requirements Template

## 目的

MVPで、

**何を検証するために、何を作るのか**

を定義する。

## 主な項目

- Problem
- Target User
- Value Hypothesis
- MVP Goal
- Success Criteria
- In Scope
- Out of Scope
- User Cases
- Functional Requirements
- Critical Non-functional Requirements
- Constraints
- Open Items
- Exit Criteria

主要要件にはIDを付与する。

例：

`REQ-MVP-001`

---

# P1-02. MVP Design Template

## 目的

実装開始に必要な最小設計を残す。

## 主な項目

- Design Goal
- Architecture Overview
- Components
- Data Flow
- Interfaces
- Data Model
- Error Handling
- Technology Choices
- Security Considerations
- Constraints
- Known Technical Debt
- Design Decisions
- Exit Criteria

主要設計にはIDを付ける。

`DES-MVP-001`

---

# P1-03. Test & Validation Plan

## 目的

「何となく動いた」を防止する。

## 主な項目

- Test Objective
- Target Requirements
- Test Scope
- Risk-based Test Priority
- Automated Tests
- Manual Tests
- Exploratory Tests
- Known Limitations
- Release Criteria

主要テストにはIDを付与する。

`TEST-MVP-001`

---

# P1-04. Trial & Feedback Log

## 目的

MVPトライアルを「感想集め」で終わらせない。

## 主な項目

### Hypothesis

何を検証したか。

### Trial

何を試したか。

### Observation

何が起きたか。

### Expected / Unexpected

想定との差。

### Feedback

得られた意見。

### Assessment

- Adopt
- Hold
- Reject

### Learning

何が分かったか。

### Next Decision

次に何を判断するか。

---

# P1-05. Change Log

## 目的

重要な仕様変更・設計変更を追跡する。

## 主な項目

- Change ID
- Date
- Changed Item
- Before
- After
- Reason
- Impact
- Related Decision
- Related Requirement / Design

Decision Logとの違い：

**Decision Log = なぜ決めたか**

**Change Log = 何が変わったか**

---

# P1-06. Production Requirements

## 目的

MVPで得た学習を本番仕様へ反映する。

ゼロから作り直さない。

## 基本構造

**MVP Requirements + 差分**

として管理する。

主な差分：

- Add
- Modify
- Remove
- Keep

本番非機能要件もここで体系化する。

---

# P1-07. Production Design

## 目的

MVP設計から本番品質へ必要な部分を強化する。

主な対象：

- Security
- Performance
- Reliability
- Maintainability
- Availability
- Monitoring
- Backup
- Operations

MVP設計を無条件に流用せず、無条件に破棄もしない。

---

# 6. P2：必要時に追加する文書

# P2-01. Traceability Matrix

要件・設計・テストが増え、対応関係を一覧化した方が管理しやすくなった場合に作る。

| Requirement | Design | Test | Status |
|---|---|---|---|
| REQ-MVP-001 | DES-MVP-001 | TEST-MVP-001 | PASS |

小規模なうちは各文書内リンクだけでもよい。

---

# P2-02. Risk Register

重大リスクが複数ある場合に作る。

- Risk
- Probability
- Impact
- Mitigation
- Trigger
- Status

通常の小規模開発ではProject OverviewのCurrent Risksで十分。

---

# P2-03. Release Checklist

リリース作業が複雑になった場合に使用する。

例：

- Version
- Tests passed
- Backup
- Migration
- Environment variables
- Security check
- Rollback point
- Release note

---

# P2-04. Fast Track Change Sheet

完成後の小変更用。

### Change

何を変更するか。

### Impact Check

- Requirement
- Data Model
- Architecture
- Security
- Existing User Behavior

### Classification

- Fast Track
- Normal Process

### Required Test

何を確認するか。

---

# P2-05. Technical Debt Log

MVPで意図的に簡略化した部分が増えた場合に使用する。

重要なのは、

**単に「汚いコード」を記録するのではなく、意図的に先送りした設計判断**

を管理すること。

---

# P2-06. Operations / Maintenance Guide

完成後、継続利用・保守が必要な場合に整備する。

- Setup
- Deploy
- Backup
- Restore
- Monitoring
- Known Issues
- Update Procedure
- Emergency Procedure

---

# 7. 推奨ドキュメント構造

```text
/project
│
├─ 00_Project_Overview.md
│
├─ 01_MVP
│   ├─ MVP_Requirements.md
│   ├─ MVP_Design.md
│   └─ Test_Validation.md
│
├─ 02_Trial
│   └─ Trial_Feedback.md
│
├─ 03_Production
│   ├─ Production_Requirements.md
│   └─ Production_Design.md
│
├─ 90_Management
│   ├─ Decision_Log.md
│   ├─ Change_Log.md
│   └─ Context_Handoff.md
│
└─ 99_Optional
    ├─ Traceability_Matrix.md
    ├─ Risk_Register.md
    ├─ Release_Checklist.md
    └─ Technical_Debt.md
```

なお、

**AI Collaborative Development Standard**

と

**GrillMe Template**

はプロジェクトごとに複製するのではなく、全プロジェクト共通テンプレートとして別管理する。

---

# 8. 整備優先順位

## Step 1：最初に作る

1. **Project Overview Template**
2. **GrillMe Template**
3. **Context Handoff Template**
4. **Decision Log Template**

この4つがAI協働そのものを安定させる基盤になる。

---

## Step 2：MVP開発テンプレート

5. **MVP Requirements Template**
6. **MVP Design Template**
7. **Test & Validation Template**
8. **Trial & Feedback Template**

これで、

**企画 → MVP → 検証**

まで一通り回せる。

---

## Step 3：変更・本番化

9. **Change Log Template**
10. **Production Requirements Template**
11. **Production Design Template**

MVPで価値検証ができてから整備しても遅くない。

---

## Step 4：必要になった場合のみ

12. Traceability Matrix
13. Release Checklist
14. Risk Register
15. Fast Track Change Sheet
16. Technical Debt Log
17. Operations / Maintenance Guide

YAGNIに従い、必要性が発生してから作成する。

---

# 9. 最小ドキュメントセット

最初から17種類すべてを整備する必要はない。

AI協働開発の最小セットは以下とする。

### Common

1. AI Collaborative Development Standard
2. GrillMe Template

### Project

3. Project Overview
4. Context Handoff
5. Decision Log

### MVP

6. MVP Requirements
7. MVP Design
8. Test & Validation
9. Trial & Feedback

この9種類で、初期のAI協働開発プロセスは十分運用可能と考える。

---

# 10. 設計方針

ドキュメント体系自体もMVPとして整備する。

最初から完全なテンプレート群を作らない。

まず、

**Project Overview → GrillMe → Context Handoff → Decision Log**

の4テンプレートを整備して実際の開発で使用する。

使用結果から、

- 項目が多すぎる
- 項目が不足している
- AIが誤解する
- 重複している
- 更新されなくなる

といった問題を確認し、テンプレート自体も継続改善する。