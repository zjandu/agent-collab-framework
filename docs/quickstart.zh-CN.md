# 快速开始

## 1. 最小用法

在你的项目根目录创建：

```text
/.agent-collab
  tasks.md
  timeline.md
```

`tasks.md` 记录要做的事情。

`timeline.md` 记录任务推进过程。

这已经足够支持最简单的多 Agent 协作。

## 2. 标准用法

如果项目复杂，使用：

```text
/.agent-collab
  rules.md
  tasks/
  receipts/
  evidence/
  decisions/
  timeline.md
  locks.md
```

## 3. 第一个任务

创建一个 Work Item：

```yaml
id: T-0001
type: task
title: Add receipt writer
owner: backend-agent
status: assigned
goal: Add a local receipt writer for agent execution records.
scope: packages/agent-collab/**
done_criteria:
  - Receipt can be written.
  - Required fields are validated.
risk_level: medium
review_required: true
```

## 4. Agent 接单

Agent 提交 Receipt：

```yaml
type: accepted
summary: Accepted T-0001.
changed_scope: []
evidence: []
risks: none
next: implement receipt writer
```

## 5. 完成后提交证据

```yaml
type: ready_for_review
summary: Implemented receipt writer and validation.
changed_scope:
  - packages/agent-collab/receipt-writer.ts
evidence:
  - E-0001
risks: none
next: reviewer should run tests
```

## 6. 复验后给出决策

```yaml
decision: pass
reason: Required fields validated and tests pass.
evidence_checked:
  - E-0001
next_owner: coordinator
next_action: close T-0001
```

## 7. 给 Agent 的一句话

先读任务，再确认 Owner，再执行；完成时留下回执和证据；复验时写清理由。
