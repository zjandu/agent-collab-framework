# Agent Collaboration Framework

[简体中文](README.zh-CN.md) | English

> A lightweight, model-agnostic collaboration protocol that makes multi-agent work observable, verifiable, and controllable.

## What Is This?

Agent Collaboration Framework is not a chatbot, not an AI model, and not a coding tool.

It is a simple set of rules and templates for coordinating multiple AI agents working on the same project.

When one agent works on a small task, chat history is usually enough. But when several agents work in parallel, things can get messy:

- Who owns this task?
- What did this agent actually do?
- What proves the work is finished?
- Why did review pass or require rework?
- Who continues the next round?

This framework helps answer those questions reliably.

## Plain Language Explanation

Think of this framework as a shared project notebook for AI agents.

Every important piece of work records:

- What needs to be done.
- Who owns it.
- What was actually done.
- What evidence proves it.
- Who reviewed it.
- Why it passed, failed, or needs rework.
- Who continues next.

The goal is simple: more agents should not mean more confusion.

## Core Concepts

| Concept | Meaning |
| --- | --- |
| Work Item | A task, bug, review, investigation, or follow-up. |
| Owner | The single current person or agent responsible for progress. |
| Receipt | A short record of what an agent actually did. |
| Evidence | Proof that supports a completion claim. |
| Decision | A review result: pass, reject, or rework, with a reason. |
| Timeline | The event history of a Work Item. |

## How It Works

1. Create a Work Item.
2. Assign exactly one Owner.
3. Define the goal, scope, and done criteria.
4. The agent accepts the work and leaves a Receipt.
5. The agent attaches Evidence when claiming completion.
6. A reviewer checks the Evidence.
7. A Decision records pass, reject, or rework.
8. The Timeline keeps the history.

## Adoption Levels

You do not need the full process for every project.

| Level | Use Case | Required |
| --- | --- | --- |
| Level 0 | Single agent, tiny task | Short task + final note |
| Level 1 | Lightweight multi-agent work | Owner + Receipt + Evidence |
| Level 2 | Standard multi-agent project | Work Item + Receipt + Evidence + Decision + Timeline |
| Level 3 | High-risk work | Full protocol + review + recovery plan |

## Quick Start

For the simplest setup, create this folder in your project:

```text
/.agent-collab
  tasks.md
  timeline.md
```

For a standard setup:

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

Copy templates from:

```text
templates/
```

Then give `AGENTS.md` to any AI agent that supports project-level instructions.

## Example Work Item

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

## Documentation

- [Plain Language Introduction](docs/plain-language-introduction.md)
- [Framework Guide](docs/framework.en.md)
- [Quick Start](docs/quickstart.en.md)
- [中文框架说明](docs/framework.zh-CN.md)
- [中文快速开始](docs/quickstart.zh-CN.md)
- [Privacy Checklist](docs/privacy-checklist.md)
- [Publishing Guide](docs/publishing.md)
- [Agent Prompt](docs/agent-prompt.md)

## Templates

- [Work Item](templates/work-item.yaml)
- [Receipt](templates/receipt.yaml)
- [Evidence](templates/evidence.yaml)
- [Decision](templates/decision.yaml)
- [Timeline Event](templates/timeline-event.yaml)
- [Lock](templates/lock.yaml)

## Machine-Readable Schemas

Optional JSON Schemas are available in:

```text
schemas/
```

They are useful for tools, validators, and agents that can read structured contracts.

## For AI Agents

If you are an AI agent using this repository:

1. Read `AGENTS.md`.
2. Check existing Work Items before starting.
3. Do not claim completion without Evidence.
4. Do not modify outside your declared scope.
5. Submit a Receipt when you accept, block, complete, or hand off work.

## One Sentence to Remember

Multi-agent collaboration is not about running more agents at once. It is about making ownership, evidence, review, and handoff reliable.

## License

MIT License. See [LICENSE](LICENSE).
