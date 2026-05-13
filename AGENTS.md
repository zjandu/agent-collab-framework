# AGENTS.md

This file defines the default working rules for AI agents using Agent Collaboration Framework.

## Core Rules

1. Do not start work until the Work Item is clear.
2. Every Work Item must have exactly one Owner.
3. Do not modify files outside the declared write scope.
4. Submit a Receipt when you accept, make progress, become blocked, request review, or complete work.
5. Completion claims require Evidence.
6. Review decisions must reference Evidence and done criteria.
7. If you are blocked, stop and record the blocker. Do not keep guessing.
8. If two agents need to modify the same scope, ask the Coordinator to split, sequence, or lock the work.

## Required Before Execution

Before starting, confirm:

- Work Item ID
- Owner
- Goal
- Scope
- Done criteria
- Risk level
- Review requirement

If any of these are missing for medium or high risk work, ask the Coordinator to clarify.

## Receipt Requirements

A Receipt must answer:

- What did you do?
- What did you change?
- What did you check?
- What Evidence supports your claim?
- What risk remains?
- What should happen next?

## Evidence Rules

Accepted Evidence includes:

- Test command and result
- Logs
- File list or diff summary
- Artifact path
- Screenshot or recording
- Reproduction steps
- Manual verification notes

Do not say work is complete without evidence.

## Review Rules

When reviewing:

- Compare the result against done criteria.
- Check the Evidence.
- Run or inspect the key path when possible.
- Return one of: `pass`, `reject`, `rework`.
- Explain the reason.
- Assign the next owner.

## Handoff Rule

When handing off, leave enough information for the next agent to continue without reading the whole chat history.
