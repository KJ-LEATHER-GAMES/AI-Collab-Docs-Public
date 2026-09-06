# MVP Requirements

> **目的**  
> 本ドキュメントは、MVPで検証したい価値仮説を明確にし、その検証に必要なUser Case・機能要件・重要非機能要件・Scopeを定義するために使用する。
>
> MVP Requirementsは、単なる機能一覧ではない。
>
> **「何を検証するために、何を作るのか」**
>
> を明確にし、MVP Designを開始できる状態を作ることを目的とする。
>
> MVP要件の詳細については、本ドキュメントを **Source of Truth** とする。

---

# 1. 基本情報

| 項目 | 内容 |
|---|---|
| Project Name | `<プロジェクト名>` |
| Project ID | `<プロジェクトID>` |
| Document | MVP Requirements |
| Version | `v0.1` |
| Last Updated | `<YYYY-MM-DD>` |
| Status | `<Draft / Active / Complete>` |

---

# 2. 本ドキュメントの役割

MVP Requirementsでは、以下を定義する。

- どのProblemを対象とするか
- 誰のためのMVPか
- どのValue Hypothesisを検証するか
- MVPで何を確認・達成したいか
- 何をもって成功と判断するか
- MVPに含めるもの / 含めないもの
- 主要なUser Case
- MVPとして必要なFunctional Requirements
- MVP成立に重大なCritical Non-functional Requirements
- 要件定義時点で守るべきConstraints
- 現時点の未決事項
- MVP Designへ進むためのExit Criteria

### 基本構造

```text
Problem
  ↓
Target User
  ↓
Value Hypothesis
  ↓
MVP Goal
  ↓
Success Criteria
  ↓
User Cases
  ↓
Requirements
```

### 責任範囲

本ドキュメントは、

**MVPで「何を満たす必要があるか」**

を定義する。

以下のような、

**「どう実現するか」**

は原則としてMVP Designで扱う。

- アーキテクチャ
- コンポーネント構成
- データモデル
- API設計
- 内部処理方式
- 技術選定
- 実装方式

また、具体的なテストケース・検証手順は **Test & Validation Plan** で扱う。

---

# 3. Problem

## 解決したいProblem

`<今回のMVPで対象とする問題を簡潔に記載する>`

## 現在の状態

`<現状どのような問題・不便・非効率が存在しているか>`

## なぜMVPで検証するのか

`<まだ不確実な点、確認したい点を記載する>`

### 記載ルール

Solutionから書き始めない。

まず、

**「何が問題なのか」**

を明確にする。

---

# 4. Target User

## Primary User

`<MVPの主な対象ユーザー>`

## User Context

`<どのような状況・業務・場面で利用するか>`

### 記載ルール

Target Userは可能な範囲で具体化する。

ただし、MVP段階で不要な詳細ペルソナ作成は行わない。

---

# 5. Value Hypothesis

MVPで検証したい価値仮説を記載する。

| Hypothesis ID | Value Hypothesis |
|---|---|
| VH-001 | `<対象ユーザーが○○できれば、△△という価値を得られる>` |
| VH-002 | `<必要な場合のみ追加>` |

### 記載ルール

Value Hypothesisは、

**機能そのものではなく、その機能によって得られる価値**

を中心に記載する。

悪い例：

> 一覧画面を作る。

良い例：

> 必要な情報を一覧で確認できれば、確認漏れを減らせる。

### Requirementとの関連

すべてのRequirementをValue Hypothesisへ強制的に紐付ける必要はない。

ただし、

- MVP成立に重要なRequirement
- 価値検証との関係が分かりにくいRequirement
- Scope拡大につながりやすいRequirement

については、`Related Hypothesis / MVP Goal` を明示する。

---

# 6. MVP Goal

MVPで何を確認・達成したいかを記載する。

`<MVP Goal>`

### 例

> 対象ユーザーが主要な操作を一連で完了でき、その機能が実際の課題解決に役立つ可能性を確認する。

### 記載ルール

MVP Goalは、

**何を目指すか**

を定義する。

達成判定条件は次のSuccess Criteriaへ分離する。

---

# 7. Success Criteria

MVP Goalを達成したと判断するための条件を定義する。

| ID | Success Criteria | Status |
|---|---|---|
| SC-MVP-001 | `<成功と判断する条件>` | `<Not Evaluated / Not Met / Partially Met / Met>` |
| SC-MVP-002 | `<成功と判断する条件>` | `<Status>` |

### 記載ルール

Success Criteriaは、

**「何をもってMVP Goalを達成したと判断するか」**

を記載する。

有効な場合は定量条件を使用してよい。

ただし、数値化そのものを目的にしない。

具体的な検証方法・テスト手順はTest & Validation Planへ分離する。

---

# 8. Scope

## 8.1 In Scope

今回のMVPで実際に対象とするもの。

- `<対象>`
- `<対象>`

---

## 8.2 Out of Scope

今回のMVPでは明示的に対象外とするもの。

- `<対象外>`
- `<対象外>`

---

## 8.3 Later

将来的には検討する可能性があるが、今回のMVPには含めないもの。

- `<後工程候補>`
- `<後工程候補>`

### Scope Rule

ScopeのSource of Truthは、本セクションとする。

個々のRequirementへ毎回Scope属性を付与しない。

ただし、境界が誤解されやすいRequirementについては、

`Scope Note`

で補足してよい。

### Scope変更ルール

Later / Out of Scopeを、明示的な意思決定なしにIn Scopeへ移動しない。

「あると便利」

「将来必要かもしれない」

という理由だけでRequirementを追加しない。

---

# 9. User Cases

MVPで成立させたい主要利用ケースを記載する。

## UC-MVP-001

**Actor**

`<誰が>`

**Goal**

`<何をしたいか / 何を達成したいか>`

**Trigger / Situation**

`<どのような状況で利用するか>`

**Expected Outcome**

`<利用後に何が実現されるか>`

---

## UC-MVP-002

**Actor**

`<誰が>`

**Goal**

`<目的>`

**Trigger / Situation**

`<状況>`

**Expected Outcome**

`<期待結果>`

---

### User Case記載ルール

User Caseでは、

**誰が・何のために・どのような状況で・どの結果を期待するか**

を把握できる粒度とする。

原則として以下までは記載しない。

- 詳細なMain Flow
- Alternate Flow
- Exception Flow
- 詳細なPreconditions
- 詳細なPostconditions

必要になった場合は設計またはテスト側で具体化する。

---

# 10. Requirement Management Rule

MVP Requirementsでは、正式に追跡するRequirementへ一意のIDを付与する。

## Requirement ID

```text
REQ-MVP-001
REQ-MVP-002
REQ-MVP-003
```

Functional / Critical Non-functionalでID体系を分けない。

Requirementの種類は`Type`で区別する。

---

## Requirement Type

使用するTypeは原則として以下とする。

- `Functional`
- `Critical Non-functional`

---

## Priority

Requirementの優先度は2段階とする。

### Must

**これがなければMVPの成立または価値検証ができない。**

### Should

**MVPには含めたいが、必要に応じて削減候補にできる。**

`Could / Won't` は使用しない。

MVP外の項目はScopeの `Later / Out of Scope` で管理する。

---

# 11. Functional Requirements

Functional Requirementは、

**ユーザーまたは外部から観測可能で、独立して充足判定できる振る舞い単位**

で記載する。

内部処理・UI部品・実装手段単位へ過度に分割しない。

---

## REQ-MVP-001

| Attribute | 内容 |
|---|---|
| Type | `Functional` |
| Requirement | `<ユーザーまたはシステムが満たすべき振る舞い>` |
| Priority | `<Must / Should>` |
| Related Hypothesis / MVP Goal | `<必要時のみ>` |
| Scope Note | `<必要時のみ>` |
| Note | `<必要時のみ>` |

### Acceptance Criteria

`<必要な場合のみ記載>`

- `<充足条件>`
- `<充足条件>`

---

## REQ-MVP-002

| Attribute | 内容 |
|---|---|
| Type | `Functional` |
| Requirement | `<Requirement>` |
| Priority | `<Must / Should>` |
| Related Hypothesis / MVP Goal | `<必要時のみ>` |
| Scope Note | `<必要時のみ>` |
| Note | `<必要時のみ>` |

### Acceptance Criteria

`<必要な場合のみ記載>`

---

# 12. Critical Non-functional Requirements

本セクションでは、

**MVPの成立または価値検証に重大な影響を与える非機能要件のみ**

を記載する。

以下を網羅的に定義することは目的としない。

- Performance
- Security
- Reliability
- Availability
- Maintainability
- Scalability
- Usability
- Compatibility

### 記載判断基準

次の問いにYesの場合、MVP Requirementsへ記載する。

> **この条件を満たさない場合、MVPの価値検証が成立しない、または検証結果が大きく歪むか？**

Yesでなければ、原則としてProduction Requirementsまで先送りする。

該当するCritical Non-functional Requirementがない場合：

`なし`

と明示する。

---

## REQ-MVP-XXX

| Attribute | 内容 |
|---|---|
| Type | `Critical Non-functional` |
| Requirement | `<重大な非機能条件>` |
| Priority | `<Must / Should>` |
| Related Hypothesis / MVP Goal | `<必要時のみ>` |
| Scope Note | `<必要時のみ>` |
| Note | `<必要時のみ>` |

### Acceptance Criteria

`<必要な場合のみ記載>`

---

# 13. Acceptance Criteria Rule

Acceptance Criteriaは、すべてのRequirementへ必須とはしない。

以下の場合に使用する。

- Requirement本文だけでは解釈が分かれる
- Must Requirementとして重要
- Value Hypothesisの検証結果へ大きく影響する
- 満たした / 満たしていないの判断が曖昧
- 設計・実装時に誤解が生じやすい

### 原則

Acceptance Criteriaは、

**Requirementを明確にするための条件**

として使用する。

詳細なテストケース・テスト手順へ展開しすぎない。

それらはTest & Validation Planへ分離する。

---

# 14. Constraints

MVPの要件・設計・実装判断に影響する主要制約を記載する。

| ID | Constraint | Impact |
|---|---|---|
| CON-MVP-001 | `<制約>` | `<MVPへの影響>` |

### 例

- API利用不可
- 特定ブラウザのみ対応
- 利用可能な外部サービス制限
- コスト上限
- データ保存場所の制限
- 開発環境制約
- 外部公開不可

該当するConstraintがない場合：

`なし`

と明示する。

### ConstraintとRequirementの違い

Constraintは、

**選択可能な設計・実装範囲を制限する条件**

として扱う。

ユーザーまたはシステムが満たすべき振る舞いそのものはRequirementとして管理する。

---

# 15. Open Items

未確定事項は以下へ分類する。

## 15.1 Now

MVP Designを開始する前に決める必要がある。

| ID | Open Item | なぜ今必要か |
|---|---|---|
| OPN-MVP-001 | `<未決事項>` | `<理由>` |

---

## 15.2 Later

後工程で決めても現在のMVP Designを妨げない。

| ID | Open Item | Revisit Timing |
|---|---|---|
| OPN-MVP-002 | `<未決事項>` | `<再検討タイミング>` |

---

## 15.3 Not Now

今回は意図的に判断しない。

| ID | Open Item | 理由 |
|---|---|---|
| OPN-MVP-003 | `<未決事項>` | `<判断しない理由>` |

### Open Item Rule

MVP RequirementsをCompleteにするために、

**すべての未決事項を解消する必要はない。**

ただし、

**Nowが残っている状態では、原則としてMVP要件定義フェーズを完了しない。**

該当するOpen Itemがない場合：

`なし`

と明示する。

---

# 16. MVP Requirements Exit Criteria

MVP Requirementsは、

**すべての要件を完全に確定した時点**

ではなく、

**MVP Design開始を妨げる重大な曖昧さがなくなった時点**

で完了できる。

以下を確認する。

| ID | Exit Criteria | Status |
|---|---|---|
| EXIT-MVP-REQ-01 | Problemが明確 | `<Met / Not Met>` |
| EXIT-MVP-REQ-02 | Target Userが明確 | `<Met / Not Met>` |
| EXIT-MVP-REQ-03 | Value Hypothesisが明確 | `<Met / Not Met>` |
| EXIT-MVP-REQ-04 | MVP Goalが定義済み | `<Met / Not Met>` |
| EXIT-MVP-REQ-05 | Success Criteriaが定義済み | `<Met / Not Met>` |
| EXIT-MVP-REQ-06 | In Scope / Out of Scope / Laterが明確 | `<Met / Not Met>` |
| EXIT-MVP-REQ-07 | 主要User Casesが定義済み | `<Met / Not Met>` |
| EXIT-MVP-REQ-08 | Must Requirementsが特定済み | `<Met / Not Met>` |
| EXIT-MVP-REQ-09 | 必要なCritical Non-functional Requirementsが定義済み | `<Met / Not Met / N/A>` |
| EXIT-MVP-REQ-10 | NowのOpen Itemがない | `<Met / Not Met>` |
| EXIT-MVP-REQ-11 | Must Requirementが充足判定可能な粒度 | `<Met / Not Met>` |
| EXIT-MVP-REQ-12 | MVP Design開始を妨げる重大な矛盾がない | `<Met / Not Met>` |

### Exit Rule

すべての必須Exit CriteriaがMetになった場合、

MVP Requirementsを `Complete` とし、MVP Designへ進むことができる。

`Later / Not Now` が残っていてもよい。

---

# 17. 必須項目ルール

## 常に必須

以下は、MVP Requirementsを成立させるために必ず記載する。

- Problem
- Target User
- Value Hypothesis
- MVP Goal
- Success Criteria
- In Scope / Out of Scope / Later
- User Cases
- Functional Requirements
- Exit Criteria

---

## 該当時必須

以下は、該当する場合に必ず記載する。

- Critical Non-functional Requirements
- Constraints
- Open Items

該当しない場合は空欄にせず、

`なし`

と記載する。

---

# 18. Project Overviewとの責任分担

Project OverviewとMVP Requirementsでは、一部の情報が関連する。

ただし、詳細情報を二重管理しない。

## Project Overview

Project Overviewでは、現在地把握に必要な要約を扱う。

例：

- Project Purpose
- Target User概要
- Value概要
- Current Phase
- Scope概要
- 主要Success Criteria
- 主要Decision
- Current Risks
- Next Action

---

## MVP Requirements

MVP Requirementsでは、MVP要件の詳細を扱う。

例：

- MVPで扱うProblem
- Target UserのMVP利用文脈
- Value Hypothesis
- MVP Goal
- MVP Success Criteria
- 詳細Scope
- User Cases
- Requirements
- Constraints
- Open Items
- Exit Criteria

### Source of Truth Rule

MVP要件の詳細についてProject Overviewと本ドキュメントに差異がある場合、

**MVP Requirementsを優先する。**

ただし、矛盾を検出した場合は放置せず、Project Overview側の更新要否を確認する。

---

# 19. 他ドキュメントとの境界

## MVP Design

MVP Requirements：

**何を満たすか**

MVP Design：

**どう実現するか**

---

## Test & Validation Plan

MVP Requirements：

**何を満たす必要があるか**

Test & Validation：

**それをどう確認するか**

---

## Trial & Feedback

MVP Requirements：

**何を検証しようとしていたか**

Trial & Feedback：

**実際に何が起き、何を学んだか**

---

## Production Requirements

MVP Requirements：

**MVPで価値仮説を検証するために必要な要件**

Production Requirements：

**MVPで得た学習を踏まえ、本番利用のために追加・変更・削除する要件**

---

# 20. 要件追加判断ルール

新しいRequirementを追加する前に、以下を確認する。

1. どのProblemまたはValue Hypothesisに関係するか
2. MVP Goal達成に必要か
3. User Case成立に必要か
4. Must / Shouldのどちらか
5. In Scopeに含めるべきか
6. Laterで十分ではないか
7. 「将来必要かもしれない」だけで追加していないか

### YAGNI Rule

必要性が確認されていない、

- 機能
- 拡張性
- 設定項目
- 汎用化
- 例外対応
- 非機能要件

を、念のためMVPへ追加しない。

---

# 21. Requirement記述ルール

Functional Requirementは原則として、

> **`<Actor / System>` は `<observable behavior>` できること。**

のように、外部から確認可能な振る舞いとして記載する。

### 良い例

> ユーザーは登録済みタスクの期限を変更できること。

### 避ける例

> Editボタンを押したらupdateTask()を実行し、DBのdue_dateをUPDATEすること。

後者は実装方法であり、MVP Designまたは実装仕様として扱う。

### 判定基準

1 Requirementは原則として、

**独立して「満たした / 満たしていない」を判断できる単位**

とする。

---

# 22. 更新ルール

MVP Requirementsは、MVP要件に意味のある変更が発生した場合に更新する。

主な更新トリガー：

- Value Hypothesisの変更
- MVP Goalの変更
- Success Criteriaの変更
- Scope変更
- User Case追加・削除・変更
- Must Requirementの追加・削除・変更
- Critical Non-functional Requirementの変更
- 重大Constraintの追加・変更
- Now Open Itemの追加・解消

軽微な実装変更のたびに更新しない。

実装方式だけの変更は、原則としてMVP Design側で管理する。

---

# 23. AI運用ルール

AIはMVP Requirementsを作成・更新・参照する際、以下に従う。

1. MVP Requirementsを単なる機能一覧にしない。
2. Problem → Target User → Value Hypothesis → MVP Goal → Requirementsのつながりを確認する。
3. Requirement追加時に、MVP GoalまたはUser Caseへの必要性を確認する。
4. 主要Requirementのみ必要に応じてValue Hypothesis / MVP Goalとの関連を明示する。
5. すべてのRequirementへ過剰なトレーサビリティを要求しない。
6. Functional Requirementは外部から観測可能な振る舞い単位で記載する。
7. 実装方法をRequirementへ混入させない。
8. Non-functional Requirementを網羅的に追加しない。
9. MVP成立・価値検証に重大なNon-functional Requirementだけを扱う。
10. Requirement IDは `REQ-MVP-xxx` を使用する。
11. PriorityはMust / Shouldの2段階とする。
12. Could / Won'tを追加せず、Later / Out of Scopeを使用する。
13. Acceptance Criteriaを全Requirementへ強制しない。
14. 曖昧さ・重要性が高いRequirementのみAcceptance Criteriaで補強する。
15. Scopeは文書冒頭で一元管理する。
16. 境界が曖昧なRequirementのみScope Noteを使用する。
17. Later / Out of Scopeをユーザー承認なしにIn Scopeへ移動しない。
18. Now / Later / Not Nowを区別する。
19. Nowが残ったまま要件定義完了としない。
20. Later / Not Nowを無理に解消しない。
21. Project Overviewと本ドキュメントの情報を二重に詳細管理しない。
22. MVP要件の詳細は本ドキュメントをSource of Truthとする。
23. MVP Design開始を妨げる曖昧さがなくなれば、すべてを完全確定するまで要件定義を続けない。
24. 「念のため」「将来必要かもしれない」だけで要件を追加しない。
25. MVP Requirements自体も必要十分なサイズに維持する。

---

# 24. 文書サイズ管理ルール

MVP Requirementsは、

**MVP Designを開始するために必要な情報**

へ集中させる。

以下を理由に肥大化させない。

- 将来本番で必要になるかもしれない
- 全ケースを網羅したい
- 完全なトレーサビリティを確保したい
- 詳細なテスト条件まで残したい
- 実装方法まで先に決めたい

詳細情報が必要になった場合は、

- MVP Design
- Test & Validation
- Trial & Feedback
- Production Requirements
- Decision Log
- Traceability Matrix

など適切な文書へ分離する。

---

# 25. 最重要原則

MVP Requirementsの目的は、

**完成版システムの仕様を最初から定義することではない。**

目的は、

**価値仮説を検証するために必要な最小要件を明確にし、MVP Designを開始できる状態を作ること**

である。

したがって、

**全部を決めてから進むのではなく、次のフェーズを安全に開始するために必要なことが決まった時点で止める。**

MVP RequirementsそのものにもYAGNIを適用する。