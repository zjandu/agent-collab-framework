# Quick Start

## 1. Minimal Setup

Create this folder in your project root:

```text
/.agent-collab
  tasks.md
  timeline.md
```

`tasks.md` records what needs to be done.

`timeline.md` records how work progresses.

This is enough for the simplest multi-agent workflow.

## 2. Standard Setup

For larger projects, use:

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

## 3. Create the First Work Item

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

## 4. Agent Accepts Work

The agent submits a Receipt:

```yaml
type: accepted
summary: Accepted T-0001.
changed_scope: []
evidence: []
risks: none
next: implement receipt writer
```

## 5. Submit Evidence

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

## 6. Review Decision

```yaml
decision: pass
reason: Required fields validated and tests pass.
evidence_checked:
  - E-0001
next_owner: coordinator
next_action: close T-0001
```

## 7. One Sentence for Agents

Read the task, confirm the Owner, execute within scope, leave receipts and evidence, and make review decisions with reasons.
