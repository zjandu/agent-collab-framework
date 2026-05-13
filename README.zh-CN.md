# Agent Collaboration Framework

简体中文 | [English](README.md)

> 一套轻量、模型无关的多 Agent 协作协议，让多 Agent 工作可观察、可复验、可控制。

## 这是什么？

Agent Collaboration Framework 不是聊天机器人，不是新的 AI 模型，也不是代码生成工具。

它是一套给多个 AI Agent 一起工作时使用的协作规则和模板。

一个 Agent 做小任务时，靠聊天记录通常够用。但多个 Agent 并行做复杂项目时，很容易出现混乱：

- 这个任务到底是谁负责？
- 这个 Agent 实际做了什么？
- 它说完成了，证据在哪里？
- 为什么复验通过，为什么要求返工？
- 下一轮任务应该由谁继续？

这个框架的目标，就是让这些问题有稳定答案。

## 用最通俗的话解释

你可以把它理解成一个给 AI Agent 使用的“项目协作记录本”。

每一件重要工作都记录：

- 要做什么。
- 谁负责。
- 实际做了什么。
- 用什么证明完成了。
- 谁检查过。
- 为什么通过、失败或需要返工。
- 下一步谁继续。

目标很简单：Agent 变多，不应该让项目更乱。

## 核心概念

| 概念 | 含义 |
| --- | --- |
| Work Item | 工作项，可以是任务、缺陷、复验、调查或下一轮跟进。 |
| Owner | 当前唯一负责人。 |
| Receipt | 回执，记录 Agent 实际做了什么。 |
| Evidence | 证据，证明完成声明不是空口说的。 |
| Decision | 决策，复验后的通过、驳回或返工结论。 |
| Timeline | 时间线，记录工作项的推进历史。 |

## 它如何工作？

1. 创建一个 Work Item。
2. 指定唯一 Owner。
3. 写清目标、范围和完成标准。
4. Agent 接单，并留下 Receipt。
5. Agent 声称完成时附上 Evidence。
6. Reviewer 检查 Evidence。
7. Decision 记录通过、驳回或返工的理由。
8. Timeline 保存完整历史。

## 采用等级

不是所有项目都需要完整流程。

| 等级 | 适用场景 | 需要什么 |
| --- | --- | --- |
| Level 0 | 单 Agent 小任务 | 简短任务 + 完成说明 |
| Level 1 | 轻量多 Agent 协作 | Owner + Receipt + Evidence |
| Level 2 | 标准多 Agent 项目 | Work Item + Receipt + Evidence + Decision + Timeline |
| Level 3 | 高风险任务 | 完整协议 + 复验 + 恢复方案 |

## 快速开始

最简单只需要在你的项目里创建：

```text
/.agent-collab
  tasks.md
  timeline.md
```

标准结构：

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

从这里复制模板：

```text
templates/
```

然后把 `AGENTS.md` 交给任何支持项目级指令的 AI Agent。

## 示例 Work Item

```yaml
id: T-0001
type: task
title: Add receipt writer
owner: backend-agent
status: assigned
goal: Add a local receipt writer for agent execution records.
scope:
  write:
    - packages/agent-collab/**
done_criteria:
  - Receipt can be written.
  - Required fields are validated.
risk_level: medium
review_required: true
```

## 文档

- [通俗介绍](docs/plain-language-introduction.md)
- [中文框架说明](docs/framework.zh-CN.md)
- [中文快速开始](docs/quickstart.zh-CN.md)
- [English Framework Guide](docs/framework.en.md)
- [English Quick Start](docs/quickstart.en.md)
- [隐私检查清单](docs/privacy-checklist.md)
- [发布说明](docs/publishing.md)
- [Agent 提示词](docs/agent-prompt.md)

## 模板

- [Work Item](templates/work-item.yaml)
- [Receipt](templates/receipt.yaml)
- [Evidence](templates/evidence.yaml)
- [Decision](templates/decision.yaml)
- [Timeline Event](templates/timeline-event.yaml)
- [Lock](templates/lock.yaml)

## 机器可读 Schema

可选 JSON Schema 放在：

```text
schemas/
```

它们适合工具、校验器，以及能读取结构化协议的 Agent 使用。

## 给 AI Agent 的规则

如果你是使用这个仓库的 AI Agent：

1. 先读 `AGENTS.md`。
2. 开始前检查已有 Work Item。
3. 没有 Evidence，不要宣称完成。
4. 不要修改声明范围之外的内容。
5. 接单、阻塞、完成或交接时，都要提交 Receipt。

## 最后记住一句话

多 Agent 协作的关键不是同时运行更多 Agent，而是让责任、证据、复验和交接变得可靠。

## 许可证

MIT License。见 [LICENSE](LICENSE)。
