# Plain Language Introduction / 通俗介绍

## 中文

### 这个项目是做什么的？

这个项目不是一个聊天机器人，也不是一个新的 AI 模型。

它是一套“协作规则”。

当你让多个 AI Agent 一起做一个复杂项目时，它们可能会同时处理不同部分：

- 一个负责前端界面。
- 一个负责后端接口。
- 一个负责手机端。
- 一个负责自动化测试。
- 一个负责检查结果。

如果没有规则，它们很容易出现这些问题：

- 不知道谁负责哪件事。
- 两个 Agent 重复做同一件事。
- 一个 Agent 说完成了，但没有证据。
- 检查的人不知道为什么通过或驳回。
- 下一轮任务不知道该交给谁。

Agent Collaboration Framework 就是为了解决这些问题。

### 可以把它理解成什么？

你可以把它理解成一个多人协作项目里的“工作登记本”。

每件事都要写清楚：

- 这件事是什么。
- 谁负责。
- 做到哪一步。
- 做了什么。
- 用什么证明完成了。
- 谁检查过。
- 为什么通过或需要返工。
- 下一步谁继续。

### 为什么它重要？

AI Agent 做事很快，但快不等于有秩序。

当任务很多、模块很多、Agent 很多时，如果只靠聊天记录，很快就会乱。

这个框架的作用是：

- 让任务不丢。
- 让责任不乱。
- 让完成有证据。
- 让复验有理由。
- 让项目一轮一轮稳定推进。

### 谁适合用？

适合：

- 用多个 AI Agent 做项目的人。
- 想让 Agent 协作更可靠的团队。
- 做长期项目、复杂项目、开源项目的人。
- 需要记录任务、证据和决策的人。

不适合：

- 只让一个 Agent 改一两行文字的小任务。
- 不需要复验、不需要记录的临时实验。

### 最简单怎么用？

只需要在项目里准备两个文件：

```text
tasks.md
timeline.md
```

`tasks.md` 记录要做什么、谁负责。

`timeline.md` 记录任务怎么推进。

项目复杂后，再增加：

- `receipts`：记录 Agent 做了什么。
- `evidence`：保存证据。
- `decisions`：保存通过、驳回或返工的理由。

### 最后记住一句话

多个 AI Agent 一起工作时，最重要的不是同时开多少线程，而是系统能不能稳定回答：

1. 谁负责？
2. 做了什么？
3. 证据在哪里？
4. 为什么通过或返工？

## English

### What is this project?

This project is not a chatbot and not a new AI model.

It is a collaboration protocol.

When multiple AI agents work on a complex project, each agent may handle a different part:

- One handles the frontend.
- One handles the backend.
- One handles mobile.
- One handles automation tests.
- One reviews the result.

Without shared rules, problems appear quickly:

- Nobody knows who owns which task.
- Two agents do the same work.
- An agent says work is done but provides no evidence.
- A reviewer cannot explain why work passed or failed.
- The next round has no clear owner.

Agent Collaboration Framework exists to prevent that confusion.

### How should I understand it?

Think of it as a shared project notebook for AI agents.

For each piece of work, it records:

- What needs to be done.
- Who owns it.
- Current status.
- What was actually done.
- What proves it was done.
- Who reviewed it.
- Why it passed or needs rework.
- Who continues next.

### Why does it matter?

AI agents can work fast, but speed does not guarantee order.

When there are many tasks, modules, and agents, chat history alone becomes unreliable.

This framework helps:

- Keep tasks from getting lost.
- Keep ownership clear.
- Require evidence for completion.
- Require reasons for review decisions.
- Move the project forward round by round.

### Who should use it?

Use it if you:

- Work with multiple AI agents.
- Want agent collaboration to be more reliable.
- Build long-running, complex, or open-source projects.
- Need records of tasks, evidence, and decisions.

You probably do not need it for:

- Tiny one-agent edits.
- Temporary experiments that do not need review or records.

### What is the simplest way to start?

Create two files:

```text
tasks.md
timeline.md
```

`tasks.md` records what needs to be done and who owns it.

`timeline.md` records how the work moves forward.

As the project grows, add:

- `receipts`: what agents actually did.
- `evidence`: proof of completion.
- `decisions`: reasons for pass, reject, or rework.

### One sentence to remember

When multiple AI agents work together, the most important thing is not how many agents run at once. The system must reliably answer:

1. Who owns the work?
2. What was done?
3. Where is the evidence?
4. Why did review pass or require rework?
