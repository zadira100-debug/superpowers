---
name: dispatching-parallel-agents
description: Use when multiple independent tasks can be delegated and worked on concurrently, and suitable agent tools are available and authorized.
---

# Dispatching Parallel Agents

## Overview

Parallel delegation can help when tasks are independent and the environment provides suitable agent tools. Check the available tools and applicable instructions first. Do not claim to have dispatched agents or promise isolated context unless the tool actually provides those capabilities. If no suitable tool is available, work sequentially or explain the constraint.

**Core principle:** Delegate one clearly scoped task per independent problem domain, with enough context and a specific expected result.

## When to Use

Use parallel agents when all of the following are true:

- There are multiple meaningful tasks or problem domains.
- Each can proceed without decisions or outputs from the others.
- They will not edit shared files, mutate shared state, or contend for the same resources.
- A suitable delegation tool is available and its use is authorized by the user or applicable instructions.

If tasks share code, data, dependencies, or decisions, first identify and resolve those dependencies. Split by independent domains only where boundaries are clear. For exploratory work that needs a unified view, investigate together instead.

## The Pattern

### 1. Identify independent domains

Group work by subsystem or question. State the boundary and any shared interfaces. Do not treat separate files as independent if they rely on shared behavior or state.

### 2. Create focused tasks

Each agent task should include:

- Scope and goal
- Relevant context, paths, and observed failures
- Constraints on changes or actions
- Expected output, including files changed and verification performed

Give agents only the context they need, while preserving any user requirements that apply to the whole task.

### 3. Dispatch

Use the available delegation interface according to its documented behavior. Dispatch concurrently only when the tool supports it and the tasks have no blocking dependencies. Do not infer platform behavior from the examples below.

### 4. Review and integrate

Inspect each result and the actual workspace changes. Resolve overlaps or conflicts before integration. Choose verification based on the user's request, project guidance, and scope of the changes. Do not claim a test or review was run unless it was.

## Example task

```text
Investigate the failures in src/agents/agent-tool-abort.test.ts.
Read the tests and relevant implementation, identify the cause, and propose or make a focused fix within that subsystem. Do not change unrelated files. Report the cause, files changed, and checks actually run.
```

## Common Mistakes

| Mistake | Better approach |
|---|---|
| “Fix everything” | Split into bounded problem domains with explicit outcomes. |
| Treating separate files as independent | Check shared behavior, state, and dependencies first. |
| Assuming subagents exist or run in parallel | Check the available tools and their documented behavior. |
| Omitting constraints | State what may be changed and any user requirements. |
| Trusting summaries alone | Inspect workspace changes and verify proportionately. |
