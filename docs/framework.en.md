# Agent Collaboration Framework Guide

## 1. What Problem This Solves

A single agent can often handle a small task without much process.

When multiple agents work at the same time, coordination becomes the real problem:

- Ownership becomes unclear.
- File scopes overlap.
- Completion claims lack evidence.
- Reviews lack reasons.
- Blockers have no next owner.
- Follow-up work does not connect.

This framework provides a minimal collaboration protocol that makes multi-agent work observable, verifiable, and controllable.

## 2. First Principles

The framework only needs to answer four questions:

1. Who owns the work?
2. What is the current state?
3. What proves completion?
4. Who continues next?

Any process that does not help answer these questions should be treated as overhead.

## 3. Core Objects

### Work Item

A unit of work. It can be a task, bug, review, investigation, or follow-up.

Required fields:

- `id`
- `type`
- `title`
- `owner`
- `status`
- `goal`
- `scope`
- `done_criteria`

### Owner

The single current owner responsible for progress.

A Work Item may have collaborators, but it should have only one Owner.

### Receipt

A short record of what an agent actually did.

It answers:

- What did I accept?
- What did I do?
- What did I change?
- What did I check?
- What evidence did I leave?
- What risk remains?

### Evidence

Material that supports a completion claim.

Examples include test results, logs, file lists, screenshots, artifact paths, reproduction steps, and manual verification notes.

### Decision

A review outcome.

Allowed values:

- `pass`
- `reject`
- `rework`

Every Decision must include a reason and next owner.

### Timeline

The event history of a Work Item.

The timeline does not record all chat. It records important changes in ownership, state, evidence, review, and decision.

## 4. Adoption Levels

### Level 0: Single Agent / Small Task

Use for tiny, low-risk work.

Required:

- Short task description
- Completion note
- Simple verification note

### Level 1: Lightweight Multi-Agent

Use for 2 to 3 agents.

Required:

- Owner
- Receipt
- Evidence
- Simple Timeline

### Level 2: Standard Multi-Agent Project

Use when frontend, backend, mobile, automation, or testing agents work in parallel.

Required:

- Work Item
- Receipt
- Evidence
- Decision
- Timeline
- Write scope

### Level 3: High-Risk Work

Use for security, permissions, payments, data migration, deployment, or other high-risk work.

Requires the full protocol, review, evidence, and recovery plan.

## 5. State Machine

Recommended states:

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

Hard rules:

- No Owner, no `assigned`.
- No Evidence, no `ready_for_review`.
- No Decision, no `accepted_done`.
- `blocked` must include a blocker and next action.

## 6. Evidence Levels

- E0: No evidence, only a claim. Not acceptable for completion.
- E1: Descriptive evidence, such as a change summary.
- E2: Inspectable evidence, such as file lists, screenshots, or logs.
- E3: Reproducible evidence, such as test commands, reproduction steps, or artifacts.
- E4: Independent review evidence from a Reviewer or CI.

Suggested minimums:

- Low risk: E1
- Standard work: E2
- High risk: E3
- Critical path: E4

## 7. Concurrency Control

Each Work Item should declare:

- `write_scope`
- `read_scope`
- `forbidden_scope`

If two agents have overlapping `write_scope`, the Coordinator must split, sequence, or lock the work.

## 8. Failure Recovery

Pause the Work Item when:

- An agent is interrupted.
- Ownership is unclear.
- Evidence is invalid.
- Write scopes conflict.
- Review cannot reproduce the result.
- The requirement was misunderstood.

Recovery order:

1. Stop execution.
2. Record current facts.
3. Mark `blocked` or `rework_required`.
4. Assign the next Owner.
5. Reduce the scope.
6. Rewrite done criteria.

## 9. Core Checklist

Ask eight questions at the end of each round:

1. Is the Work Item clear?
2. Is there exactly one Owner?
3. Is write scope clear?
4. Is the current state correct?
5. Does the completion claim have Evidence?
6. Was review performed according to risk level?
7. Does the Decision include a reason?
8. Does the next step have an Owner?

If these questions can be answered reliably, multi-agent work has order.
