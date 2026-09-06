# AI協働開発 既存6文書 整合性パッチ v0.1.1

## 0. パッチ基本情報

| 項目 | 内容 |
|---|---|
| Patch Name | AI協働開発 既存6文書 整合性パッチ |
| Patch Version | v0.1.1 |
| Created | 2026-09-06 |
| Purpose | 既存6文書間の意味・責任範囲・運用ルールを同期し、AIが文書ごとに異なる判断をしない状態にする |
| Patch Type | Consistency / Clarification |
| Scope | 既存思想の整合化。新しい開発思想・大規模機能追加は行わない |

---

# 1. 整合性確認対象ドキュメントとバージョン

今回、以下の6文書を横断確認した。

| # | Document | Reviewed Version | Version Basis |
|---|---|---|---|
| 1 | Project Overview Template v0.1 日本語版.md | v0.1 | ファイル名および本文のVersion記載 |
| 2 | MVP Requirements Template v0.1 日本語版.md | v0.1 | ファイル名および本文のVersion記載 |
| 3 | AI協働開発 ドキュメント体系・優先度一覧.md | Version未記載 | ファイル名・本文に明示的なVersionなし。2026-09-06時点の現行ファイルをBaselineとしてレビュー |
| 4 | AI協働開発_基本運用プロセス.md | Version未記載 | ファイル名・本文に明示的なVersionなし。2026-09-06時点の現行ファイルをBaselineとしてレビュー |
| 5 | Context Handoff Template v0.1 日本語版.md | v0.1 | ファイル名に基づく |
| 6 | GrillMe Template v0.1 日本語版.md | v0.1 | ファイル名に基づく |

## Version Note

`AI協働開発 ドキュメント体系・優先度一覧.md` と `AI協働開発_基本運用プロセス.md` は、今回のレビュー時点で明示的なVersionを持っていない。

本パッチではVersionを推測して付与しない。

今後正式にVersion管理する場合は、両文書へVersion / Last Updated等のメタデータを追加し、既存版をv0.1として正式化したうえで、本パッチ適用版をv0.1.1等として管理することを推奨する。

---

# 2. 総合判定

## Result

**基本設計は整合している。全面改訂は不要。**

特に以下は一貫している。

- MVP = 価値仮説を検証できる最小構成
- YAGNIを開発と文書管理の双方へ適用する
- Project Overview = 現在地を把握するコックピット
- MVP Requirements = MVP要件詳細のSource of Truth
- Context Handoff = 会話要約ではなく再開装置
- GrillMe = 必要な意思決定だけをExit Criteriaまで進める進行制御
- 未決事項 = Now / Later / Not Now
- Scope = In Scope / Out of Scope / Later
- フェーズ終了 = 全項目完了ではなく次工程開始可能性で判断

ただし、以下の項目は文書間で意味のずれ・解釈余地があるため、本パッチで統一する。

| Patch ID | 項目 | Severity |
|---|---|---|
| PCH-001 | Critical Non-functional Requirementの採用基準 | High |
| PCH-002 | Scope分類とDecision Timing分類の分離 | Medium |
| PCH-003 | GrillMeの30問目安と個別Question Limitの関係 | Medium |
| PCH-004 | Source of Truthを情報種別単位で明確化 | Medium |
| PCH-005 | 要約文書におけるSource側IDの維持 | Medium-Low |
| PCH-006 | MVP Requirementsの目的表現を統一 | Low |

---

# 3. PCH-001 Critical Non-functional Requirementの採用基準

## Problem

`AI協働開発_基本運用プロセス.md` では、MVP段階でも以下を事前確認するとしている。

- 後から変更困難なもの
- 重大事故につながるもの
- 個人情報 / 機密情報
- 認証・認可
- データ消失
- 外部公開
- 重大な性能制約
- インフラ制約

一方、`MVP Requirements Template v0.1 日本語版.md` では、Critical Non-functional Requirementの判断基準が主に「価値検証が成立するか / 結果が歪むか」に限定されている。

このままでは、価値検証には直接影響しないが重大事故につながるセキュリティ・プライバシー要件をProductionまで先送りする解釈が成立する。

## Patch Rule

MVP段階のCritical Non-functional Requirementは、以下の**OR条件**で採用する。

> 次のいずれかに該当する場合、MVP段階でCritical Non-functional Requirementとして扱う。
>
> 1. 満たさないとMVPの成立または価値検証が成立しない、または結果が大きく歪む
> 2. 後から変更するコスト・影響が非常に大きい
> 3. セキュリティ、プライバシー、認証・認可、データ消失、外部公開等の重大事故につながる可能性がある

## Apply To

### MVP Requirements Template v0.1 日本語版.md

`# 12. Critical Non-functional Requirements` の「記載判断基準」を上記OR条件へ置換する。

また、以下の文言：

> Yesでなければ、原則としてProduction Requirementsまで先送りする。

を、以下へ変更する。

> 上記3条件のいずれにも該当しない場合は、原則としてProduction Requirementsまで先送りする。

### AI協働開発_基本運用プロセス.md

`# 8.3 非機能要件` の方針は維持する。

必要に応じて以下を追記する。

> MVP Requirementsでは、価値検証への影響だけでなく、後変更困難性および重大事故リスクもCritical Non-functional Requirementの採用基準とする。

---

# 4. PCH-002 Scope分類とDecision Timing分類の分離

## Problem

現在、以下の2つの分類軸が存在する。

### Scope

- In Scope
- Out of Scope
- Later

### Decision Timing / Open Item

- Now
- Later
- Not Now

ただし、`AI協働開発_基本運用プロセス.md` の「AIは指摘するが勝手に広げない」では、

- 今決める
- Later
- Out of Scope

が同じ分類として記載されており、Scopeと判断タイミングが混在している。

## Patch Rule

以後、以下の2軸を明確に分ける。

| Axis | Categories | Meaning |
|---|---|---|
| Scope | In Scope / Out of Scope / Later | 何を現在の対象範囲へ含めるか |
| Decision Timing | Now / Later / Not Now | いつ判断する必要があるか |

### Laterの意味

- **ScopeのLater**：将来のScope候補だが、現在のScopeには含めない
- **Decision TimingのLater**：論点自体は存在するが、現在フェーズの進行を止めないため判断を後工程へ送る

## Apply To

### AI協働開発_基本運用プロセス.md

`# 2.5 AIは指摘するが勝手に広げない` の以下：

> 今決める / Later / Out of Scope

を、次の趣旨へ変更する。

> AIはまずScope上の扱いを `In Scope / Out of Scope / Later` で整理する。  
> 未確定の判断事項については、判断タイミングを `Now / Later / Not Now` で整理する。  
> Scopeと判断タイミングを混同しない。

### Project Overview / Context Handoff / GrillMe / MVP Requirements

既存の分類構造は維持する。

必要に応じて、それぞれのLaterが異なる軸であることを補足する。

---

# 5. PCH-003 GrillMeの30問目安と個別Question Limitの関係

## Problem

上位文書では、

- 1フェーズ最大約30問を目安
- Question Budget原則30問以内

とされている。

一方、GrillMe Templateでは、個別GrillMe開始時にQuestion Limitを設定する。

両者は矛盾しないが、30問が「フェーズ全体の目安」なのか「各GrillMeの既定値」なのかが曖昧である。

## Patch Rule

> **約30問 = 1フェーズ全体に対する質問量の目安上限**  
> **Question Limit = 個別GrillMe開始時に設定する正式上限**
>
> 個別GrillMeでは、対象・Exit Criteriaに応じて必要十分なQuestion Limitを設定する。  
> 原則として30問より小さい値を優先し、Exit Criteriaを満たした時点で残質問数に関係なく終了する。

30問を消化目標にしない。

## Apply To

### AI協働開発_基本運用プロセス.md

`# 4.2 質問数` へ上記定義を追加する。

### AI協働開発 ドキュメント体系・優先度一覧.md

P0-03 GrillMe Templateの

> Question Budget：原則30問以内

を、以下の趣旨へ変更する。

> Question Limit：個別GrillMe開始前に設定する。1フェーズ全体では約30問以内を目安とするが、Exit Criteria達成を優先する。

### GrillMe Template v0.1 日本語版.md

`# 3. Question Limit` に以下を追記する。

> 上位標準における「1フェーズ約30問」は目安であり、個別GrillMeのQuestion Limitを自動的に30問とするものではない。Objective / Scope / Exit Criteriaに応じて必要十分な上限を設定する。

## Choice Count Clarification

`AI協働開発_基本運用プロセス.md` の選択肢ルールも以下へ統一する。

> 原則3択。明確に別案が必要な場合のみ4択。5択以上が必要な場合は、まず論点分割を検討する。

---

# 6. PCH-004 Source of Truthを情報種別単位で明確化

## Problem

現在、

- 正式ドキュメント = Source of Truth
- Project Overview = 現在地のコックピット
- MVP Requirements = MVP要件詳細のSource of Truth
- Context Handoff = 正式ドキュメントを優先

という方針は整合している。

ただし「Project Overviewも正式ドキュメントではないか」という解釈余地があり、単純な文書順位だけでは詳細情報と現在状態の優先関係が曖昧になる。

## Patch Rule

Source of Truthは、単純な文書ランキングではなく**情報種別ごとの主管文書**で定義する。

| Information | Source of Truth |
|---|---|
| 開発プロセス・共通ルール | AI協働開発 基本運用プロセス |
| 文書体系・整備優先順位 | AI協働開発 ドキュメント体系・優先度一覧 |
| 現在フェーズ / Current Focus / Next Action | Project Overview |
| MVP要件詳細 | MVP Requirements |
| MVP設計詳細 | MVP Design（作成後） |
| テスト・検証方法 / 結果 | Test & Validation（作成後） |
| 重要判断の理由 | Decision Log（作成後） |
| 再開用要約 | Context Handoff |
| 検討途中・壁打ち | Chat |

### Common Rule

> 詳細情報は、その情報を主管する専用文書を優先する。  
> Project Overview / Context Handoffは現在判断・再開に必要な要約を保持し、主管文書と意味がずれた場合は同期対象とする。

## Apply To

### AI協働開発_基本運用プロセス.md

`# 19. Source of Truth` に上記の情報種別ルールを追加する。

### Context Handoff Template v0.1 日本語版.md

`# 20. Source of Truth Rule` を以下の趣旨で補足する。

> 「正式ドキュメントを優先」とは、対象情報を主管する正式ドキュメントを優先することを意味する。現在フェーズ・Current Focus・Next ActionはProject Overview、MVP要件詳細はMVP Requirements等、情報種別に応じてSource of Truthを判断する。

### Project Overview Template v0.1 日本語版.md

AI運用ルールへ以下を追加する。

> Project Overviewは現在状態のSource of Truthであるが、要件・設計・テスト等の詳細仕様については各専用ドキュメントをSource of Truthとする。

### MVP Requirements Template v0.1 日本語版.md

`# 18. Project Overviewとの責任分担` の既存Source of Truth Ruleは維持する。

---

# 7. PCH-005 要約文書におけるSource側IDの維持

## Problem

Project Overview、MVP Requirements、Context Handoffには、Open Item / Constraint / Risk / Decision等のIDが存在する。

同一項目を別文書へ要約掲載する際に別IDを再発番すると、同じ対象か別対象かが判別しにくくなる。

## Patch Rule

> 他の正式ドキュメントに一意IDを持つ項目をProject Overview / Context Handoff等へ要約掲載する場合、原則としてSource側のIDを維持する。  
> 要約文書側で同じ対象へ別IDを再発番しない。

### Example

```text
MVP Requirements
CON-MVP-003

↓ 要約掲載

Project Overview
CON-MVP-003
```

要約文書固有の項目で、Sourceとなる正式項目が存在しない場合のみ、その文書のID体系で新規発番する。

## Apply To

### Project Overview Template v0.1 日本語版.md

主要決定事項 / 前提・仮定 / 主要制約 / 主要リスク / 未決事項の管理ルールへ、必要に応じて上記ID継承ルールを追記する。

### Context Handoff Template v0.1 日本語版.md

Confirmed Decisions / Open Items / Assumptions / Constraints / Current Risks等へ要約掲載する際、Source側IDを維持するルールを追記する。

### AI協働開発_基本運用プロセス.md

`# 22. トレーサビリティ` へ以下を追記する。

> 一意IDを持つ項目を別文書へ要約・参照する場合、原則としてSource側IDを維持する。

---

# 8. PCH-006 MVP Requirementsの目的表現を統一

## Problem

`AI協働開発 ドキュメント体系・優先度一覧.md` のトップ表では、MVP Requirementsの主目的が、

> MVPとして何を作るか

となっている。

一方、同文書の詳細説明およびMVP Requirements Templateでは、

> 何を検証するために、何を作るのか

と定義している。

## Patch Rule

トップ表のMVP Requirements主目的を以下へ統一する。

> **何を検証するために、何を作るか**

これにより、MVP Requirementsが単なる機能一覧ではないことを体系表からも明確にする。

---

# 9. パッチ適用後の整合性チェック

以下をすべて満たせば、本パッチ適用完了とする。

- [ ] MVPの定義が「価値仮説を検証できる最小構成」で統一されている
- [ ] Critical NFRの採用基準に、価値検証・後変更困難性・重大事故リスクの3軸が含まれている
- [ ] ScopeとDecision Timingを別軸として扱っている
- [ ] ScopeのLaterとDecision TimingのLaterの意味が区別されている
- [ ] 30問はフェーズ全体の目安であり、個別GrillMe Question Limitとは別概念になっている
- [ ] GrillMeはExit Criteria達成時に質問数を残して終了できる
- [ ] Source of Truthが情報種別ごとの主管文書で判断できる
- [ ] Project Overview / Handoffが詳細Source of Truthを上書きしない
- [ ] 要約掲載時にSource側IDを維持できる
- [ ] MVP Requirementsの目的が「何を検証するために、何を作るか」で統一されている
- [ ] YAGNI / Scope拡張禁止 / ユーザー承認原則に変更がない

---

# 10. Decision Log Template と MVP Design Template の優先順位

## Current Fact

**Decision Log Templateは現時点で未作成。**

今回の6文書レビュー対象にもDecision Log Templateは含まれていない。

## Comparison

| 観点 | Decision Log Template | MVP Design Template |
|---|---|---|
| 文書優先度 | P0 | P1 |
| 役割 | 重要判断と理由を残す共通基盤 | MVPをどう実現するか定義する |
| 他文書からの依存 | Project Overview / Context Handoff / 基本運用プロセスが参照前提 | MVP Requirements完了後に使用 |
| 今後発生する情報 | 技術選定、アーキテクチャ、重要トレードオフ | まさにこれらの判断が多数発生する |
| 後から作るリスク | 過去判断の理由を後追い復元する必要がある | Decision Log完成後でも支障なく開始できる |

## Recommendation

**Decision Log TemplateをMVP Design Templateより先に作成する。**

### Reason 1: P0基盤が未完了

既存のドキュメント体系ではDecision LogはP0であり、MVP DesignはP1である。

したがって現在は、P1へさらに進む前にP0の未完了項目を閉じる方が体系上自然である。

### Reason 2: MVP DesignでDecisionが急増する

MVP Designでは、以下の重要判断が発生する可能性が高い。

- Architecture
- Component Boundary
- Data Model
- Interface
- Technology Choice
- Error Handling
- Security Consideration
- 意図的な簡略化 / Technical Debt

Decision Logがない状態でMVP Designへ進むと、判断理由をチャットまたはDesign本文だけに残し、後からDecision Logへ再構築する必要が生じる。

### Reason 3: 仕様ドリフト防止の基盤になる

AI協働開発の主要リスクである、

- 過去判断の再議論
- 判断理由の消失
- 新チャットでの設計変更

を抑えるには、MVP Design開始前にDecision Logの受け皿を用意した方が合理的である。

## Exception

実プロジェクトでMVP Designを即時開始しなければならない緊急性がある場合は、MVP Designを先行してもよい。

ただし現在は「AI協働開発の関連ドキュメント整備」が目的であり、テンプレート整備順序を崩す合理的理由は確認されていない。

したがって、例外適用は推奨しない。

---

# 11. 推奨する次の作業順序

```text
1. 本整合性パッチ v0.1.1 を既存6文書へ反映
        ↓
2. Decision Log Template v0.1 のGrillMe
        ↓
3. Decision Log Template v0.1 日本語版を作成
        ↓
4. P0文書群の簡易整合性チェック
        ↓
5. MVP Design Template v0.1 のGrillMe
        ↓
6. MVP Design Template v0.1 日本語版を作成
        ↓
7. Test & Validation Template
        ↓
8. Trial & Feedback Template
```

---

# 12. Next Action / Done When

## Next Action

**本パッチを既存6文書へ反映した後、Decision Log Template v0.1の設計GrillMeを開始する。**

## Done When

- 本パッチの6項目が既存文書へ反映済み
- Critical NFRの判断結果が文書によって変わらない
- Scope / Decision Timingが明確に分離されている
- GrillMeの30問目安と個別Question Limitが区別されている
- Source of Truthの主管文書が情報種別ごとに判断できる
- ID継承ルールが定義済み
- Decision Log TemplateのObjective / Scope / Exit Criteria / Question Limitを設定できる

---

# 13. 最重要原則

本パッチは、新しいルールを増やして文書体系を重くすることが目的ではない。

**すでに決めた思想を文書間で同じ意味に揃え、AIが読む文書によって判断を変えない状態を作ること**を目的とする。

整合性修正後は、さらなる横断ルール追加を続けず、P0の未完了であるDecision Logを整備し、その後MVP Designへ進む。
