# Agent Collaboration Framework 中文框架说明

## 1. 这个框架解决什么问题

当只有一个 Agent 做一个小任务时，通常不需要复杂流程。

但当多个 Agent 同时工作时，协作问题会变得明显：

- 任务归属不清。
- 修改范围冲突。
- 完成声明没有证据。
- 复验没有依据。
- 阻塞没有负责人。
- 下一轮任务接不上。

这个框架提供一套最小协作协议，让多 Agent 工作可观察、可复验、可控制。

## 2. 最小原则

框架只关心四件事：

1. 谁负责？
2. 做到了哪一步？
3. 凭什么说完成？
4. 下一步谁继续？

不能帮助回答这四个问题的流程，都应该谨慎加入。

## 3. 核心对象

### Work Item

工作项。可以是任务、缺陷、复验、调查或下一轮跟进。

必填：

- `id`
- `type`
- `title`
- `owner`
- `status`
- `goal`
- `scope`
- `done_criteria`

### Owner

当前唯一负责人。

一个 Work Item 只能有一个 Owner。可以有协作者，但只能有一个主负责人。

### Receipt

回执。Agent 对自己行为留下的简短记录。

它回答：

- 我接了什么？
- 我做了什么？
- 我改了哪里？
- 我检查了什么？
- 我留下了什么证据？
- 我还担心什么？

### Evidence

证据。用于支撑完成声明。

可以是测试结果、日志、文件列表、截图、产物路径、复现步骤或人工检查记录。

### Decision

决策。复验后给出的判断。

只能是：

- `pass`
- `reject`
- `rework`

每个 Decision 都必须说明理由和下一负责人。

### Timeline

时间线。记录 Work Item 的关键状态变化。

时间线不记录所有聊天，只记录影响责任、状态、证据和决策的事件。

## 4. 采用等级

### Level 0：单 Agent / 小任务

适合低风险小改动。

只需要：

- 简短任务描述
- 完成说明
- 简单验证说明

### Level 1：轻量多 Agent

适合 2 到 3 个 Agent。

需要：

- Owner
- Receipt
- Evidence
- 简单 Timeline

### Level 2：标准多 Agent 项目

适合前端、后端、移动端、自动化并行。

需要：

- Work Item
- Receipt
- Evidence
- Decision
- Timeline
- 写入范围

### Level 3：高风险协作

适合安全、权限、支付、数据迁移、部署等高风险场景。

需要完整协议、复验、证据和恢复方案。

## 5. 状态机

推荐状态：

```text
draft
ready
assigned
accepted
in_progress
blocked
ready_for_review
reviewing
accepted_done
rejected
rework_required
closed
```

硬规则：

- 没有 Owner，不能进入 `assigned`。
- 没有 Evidence，不能进入 `ready_for_review`。
- 没有 Decision，不能进入 `accepted_done`。
- `blocked` 必须有阻塞原因和下一步动作。

## 6. 证据等级

- E0：无证据，只是声明。不能用于完成。
- E1：描述性证据，例如修改摘要。
- E2：可检查证据，例如文件列表、截图、日志。
- E3：可复现证据，例如测试命令、复现步骤、构建产物。
- E4：独立复验证据，由 Review Agent 或 CI 产生。

建议：

- 低风险任务至少 E1。
- 标准任务至少 E2。
- 高风险任务至少 E3。
- 关键路径任务需要 E4。

## 7. 并发控制

每个 Work Item 应声明：

- `write_scope`
- `read_scope`
- `forbidden_scope`

如果两个 Agent 的 `write_scope` 重叠，总控必须拆分、排序或加锁。

## 8. 失败恢复

出现以下情况时，应暂停任务：

- Agent 中断。
- Owner 不清。
- 证据无效。
- 修改范围冲突。
- 复验无法复现。
- 需求理解错误。

恢复顺序：

1. 停止继续执行。
2. 记录当前事实。
3. 标记 `blocked` 或 `rework_required`。
4. 指定下一 Owner。
5. 缩小任务范围。
6. 重新提交完成标准。

## 9. 最重要的检查清单

每轮只问八个问题：

1. 这个 Work Item 是否清楚？
2. Owner 是否唯一？
3. 写入范围是否明确？
4. 当前状态是否正确？
5. 完成声明是否有证据？
6. 复验是否按风险等级执行？
7. Decision 是否写明理由？
8. 下一步是否有负责人？

如果这八个问题能稳定回答，多 Agent 协作就有秩序。
