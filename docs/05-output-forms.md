---
title: 个人知识库 AI 协作层 · 出口形态与 GenUI 模板
version: v0.1
date: 2026-12-17
status: draft
depends: 01-product.md, 02-architecture.md
---

# 一、定位与约束

所有产出走一个出口（C6）。形态固定为三种，全部由**预注册组件模板**渲染：主持人只在会议结束时通过工具调用选模板、绑记录 ID，不生成 HTML、不生成自由排版文本。

硬约束：

1. **单一出口**：三种形态是同一个收件箱里的三种卡，不是三份文档。
2. **一屏一卡**：每张卡在一屏内读完；默认按优先级排序（§六）。
3. **数据只从记录来**：卡上的引文、证据锚、专家立场全部来自运行层记录（`EXPERT_OUTPUT` / `INTEGRATION_ITEM` / `CONFLICT_ITEM` 等），主持人调用时只传记录引用，不传正文。
4. **渲染前校验**：源锚存在、引文逐字命中原文、至少一条库外证据锚（I7）；任一不通过则该卡拦截不显示，记一次合规失败。
5. **动作只写枚举**：人的点击只产出封闭枚举 + 关联记录 ID，写回 `MEETING_REVIEW` / `INTEGRATION_REVIEW` / 冲突处置流水（`02-architecture.md` 四之二）。
6. **模板不可运行时新增**：新增/修改走注册表版本号，不允许模型现场发明组件。

---

# 二、形态类型（三种）

| 形态 | `template_id` | 用途 | 绑定记录 | 人的动作（写回） | 出现时机 |
|---|---|---|---|---|---|
| 结论表态卡 | `verdict_card` | 一场会议的一条结论半成品，带对立视角与证据 | `EXPERT_OUTPUT`、`MEETING`、`REVISION_CLAIM`（如关联） | `STANCE` + `CHANGE_DECISION`（+ `REBUTTAL_OUTCOME`）；写 `MEETING_REVIEW` | 会议产出交付时，每条结论一张 |
| 修订对照卡 | `revision_diff_card` | 同一主张的版本演化与待人工整合条目 | `INTEGRATION_ITEM`、`REVISION_NODE[]`、`INTEGRATION_REVIEW[]` | `INTEGRATION_DECISION`（4 值）；写 `INTEGRATION_REVIEW` | 整合不能自动成立、进入待审队列时 |
| 冲突单 | `conflict_ticket` | 整合不成立、不可通约或逾期未决的冲突 | `CONFLICT_ITEM` | 冲突处置枚举；写冲突池流水 | 冲突池条目或到期（2 周）升级为会议议题时 |

三种形态的边界：**能表态的给结论卡，能裁决版本的给修订卡，裁决不了的给冲突单。** 冲突单不提供「同意/反对」——它问的是这团冲突接下来怎么处理，不是让你选边。

---

# 三、GenUI 约定

## 3.1 两层结构

- **模板注册表（静态、版本化）**：系统预注册的模板定义（布局、字段 schema、可执行动作）。存在代码仓库/配置文件里，运行时只读。
- **渲染调用（运行时）**：主持人调用 `render_output(template_id, record_refs)`，渲染器按模板从运行层读记录、校验、绑定数据，产出只读卡片视图。

## 3.2 基础组件（预注册，模板只能由这些拼装）

| 组件 | 用途 | 关键 props |
|---|---|---|
| `CardShell` | 卡片外框、标题、状态、期限 | `title`, `status`, `due_at` |
| `ClaimBlock` | 逐字引文 + 源锚摘要 | `quote`, `note_id`, `anchor_fingerprint` |
| `EvidenceList` | 证据锚列表（库内/库外分标） | `items[]{kind, source, locator, quote, note_id?}` |
| `OpposingColumn` | 专家立场（专家 id、框架一句话、论点） | `expert_id`, `stance`, `points[]` |
| `DiffChain` | 修订链版本节点序列 | `nodes[]{revision_id, seq, quote, valid_time, status}`, `current_revision_id` |
| `IntegrationSourceList` | 整合源（哪个专家/产出、支持/反对/限定） | `sources[]{expert_id, output_id, role}` |
| `ConflictPair` | 两方立场并列 + 不可通约点 | `left`, `right`, `incompatibility` |
| `AgingBar` | 老化倒计时、已暂缓次数 | `created_at`, `due_at`, `defer_count` |
| `NextStep` | 下一步一句话（结构字段，不是自由文案） | `text` |
| `ActionBar` | 动作按钮（枚举） | `actions[]{action_id, label, enum}` |
| `NoteField` | 可选备注（≤200 字） | `value` |

## 3.3 卡片与文档的区别

- 卡片是**记录视图**，不是新记录：同一 `EXPERT_OUTPUT` 不会同时存在卡片副本和文本副本。
- 人点了动作之后，卡片变为已读态并显示「已记录：修改 / 关联主张 clm_0042」；流水写回后不可改，改判走新记录（I3）。

---

# 四、三类预注册模板

## T1 `verdict_card@1` 结论表态卡

**绑定**：`EXPERT_OUTPUT`（结论、源锚、库外锚、反对意见）+ `MEETING` + 可选 `REVISION_CLAIM`。

**布局**（自上而下）：`CardShell` → `ClaimBlock`（结论引文）→ `EvidenceList` → `OpposingColumn`（至少一条库内/库外不同视角）→ `NextStep` → 动作区。

**动作（写 `MEETING_REVIEW`）**：

| 控件 | 枚举 | 必填联动 |
|---|---|---|
| 立场 | `agree 同意` / `oppose 反对` / `partial 部分` | — |
| 观点改变 | `none 未改变` / `modify 修改` / `reject 否决` / `qualify 限定` | 非 `none` 时 `changed_claims[]` 必填 |
| 反驳结果 | `survived 仍站得住` / `weakened 被削弱` / `collapsed 不成立` | 仅 `stance=oppose` 时出现且必填 |

```json
{
  "template_id": "verdict_card",
  "version": 1,
  "source": "EXPERT_OUTPUT",
  "requires": ["output_id", "verdict_quote", "anchors", "opposing_view", "next_step"],
  "actions": ["agree", "oppose", "partial", "none", "modify", "reject", "qualify", "survived", "weakened", "collapsed"],
  "writes": "MEETING_REVIEW"
}
```

**主持人调用示例**

```json
{
  "tool": "render_output",
  "args": {
    "template_id": "verdict_card",
    "version": 1,
    "record_refs": {"output_id": "out_109", "meeting_id": "mtg_20261217", "claim_id": "clm_0042"}
  }
}
```

## T2 `revision_diff_card@1` 修订对照卡

**绑定**：`INTEGRATION_ITEM` + 其 `candidate_nodes[]` + `REVISION_CLAIM` 的当前链节点（`DiffChain`）+ 已有 `INTEGRATION_REVIEW[]`。

**布局**：`CardShell` → `DiffChain`（旧版 → 新版，并列分歧则并排）→ `IntegrationSourceList` → `AgingBar` → 动作区。

**动作（写 `INTEGRATION_REVIEW`）**：先逐条给 `IntegrationSourceList` 里的每个整合源打 `SOURCE_MARK`（`adopted 采纳` / `referenced 仅参考` / `excluded 不采用`），再选整条裁决 `INTEGRATION_DECISION`；采纳类裁决要求至少一条源为 `adopted`。

| `INTEGRATION_DECISION` | 标签 | 写链结果 |
|---|---|---|
| `accept_replace` | 采纳·取代 | 旧节点 `已被取代`，新节点 `生效`，`current_revision_id` 指向新节点 |
| `accept_coexist` | 采纳·并存 | 两节点 `并存分歧` |
| `reject` | 驳回 | 条目 `已裁决`，转冲突池 |
| `defer` | 暂缓 | 条目顺延 2 周；累计 2 次触发失败判定 |

```json
{
  "template_id": "revision_diff_card",
  "version": 1,
  "source": "INTEGRATION_ITEM",
  "requires": ["item_id", "claim_id", "candidate_nodes", "integration_sources", "due_at"],
  "actions": ["accept_replace", "accept_coexist", "reject", "defer"],
  "writes": "INTEGRATION_REVIEW"
}
```

## T3 `conflict_ticket@1` 冲突单

**绑定**：`CONFLICT_ITEM`。字段：`conflict_id`, `claim_id`, `left_position{expert_id, quote}`, `right_position{expert_id, quote}`, `incompatibility`（不可通约点，结构字段）, `aging{created_at, due_at, overdue_count}`，以及历次 `defer`/升级记录。

**布局**：`CardShell` → `ConflictPair` → `AgingBar` → 处置动作区。

**动作（写冲突池流水 `CONFLICT_ACTION`）**：

| 枚举 | 标签 | 结果 |
|---|---|---|
| `split` | 拆为多个议题 | 拆成子冲突分别排队，保持池上限 ≤5 |
| `escalate` | 升级为下次会议议题 | 强制进入下次会议议程，附冲突单 |
| `close` | 关闭 | 归档，记录关闭理由枚举（重复/已由新版本解决/不再相关） |

（冲突单**不**接受「选边站」：选边是结论表态卡的事，冲突单只决定这条冲突的去向。）

```json
{
  "template_id": "conflict_ticket",
  "version": 1,
  "source": "CONFLICT_ITEM",
  "requires": ["conflict_id", "claim_id", "left_position", "right_position", "incompatibility", "aging"],
  "actions": ["split", "escalate", "close"],
  "writes": "CONFLICT_POOL_LOG"
}
```

---

# 五、主持人工具协议

| 工具 | 参数 | 返回 | 说明 |
|---|---|---|---|
| `list_output_templates` | 无 | `[{template_id, version, source}]` | 只读注册表；主持人据此选模板，不能凭空造模板 |
| `render_output` | `{template_id, version, record_refs}` | `{view_id, validation: pass}` 或 `{blocked, reason}` | 只传 ID；渲染器读记录、验源锚（I7）、绑定视图 |
| `submit_output_action` | `{view_id, action_id, fields}` | `{review_id, applied}` | 只接受枚举与关联 ID（`fields.note` 可选 ≤200 字）；幂等键 `view_id + action_id`；写回流水并触发修订链更新 |

调用时序：

```mermaid
sequenceDiagram
    autonumber
    participant H as 主持人
    participant R as 渲染器
    participant U as 人
    participant M as 记忆层

    H->>R: list_output_templates()
    R-->>H: 三个已注册模板
    H->>M: 取本次会议产出记录引用
    H->>R: render_output(verdict_card@1, record_refs)
    R->>R: 校验源锚 / 库外锚 / 引文逐字
    R-->>U: 卡片进入单一收件箱
    U->>M: submit_output_action(view_id, action, 枚举)
    M->>M: 写 MEETING_REVIEW / INTEGRATION_REVIEW
    M-->>U: 已记录（卡片变已读）
```

**阻断规则**：`render_output` 校验失败 → 不显示卡片、返回 `blocked` 并记一次失败；累计 3 次触发「暂停会议」（见 `02-architecture.md` 第九章）。

---

# 六、读不完时的排序与降级

按优先级排序，不按时间倒序：

1. 待裁决的修订对照卡（有 2 周老化期，临近 `due_at` 的置顶）
2. 待处置的冲突单（老化或已升级）
3. 待表态的结论表态卡

**降级规则**：读不完时先不渲染低优先级新卡（延后到下一时段），不删校验、不降标准；同时下调会议产出量（会议频次受整理产能约束）。任何冲突单不会静默过期——到期强制升级为下次会议议题（I10）。
