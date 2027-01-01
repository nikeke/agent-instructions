---
name: coordinate-agents
description: Prepare and coordinate an actual subagent assignment, arrange an independent review, or hand off to a different main model after deciding a switch is needed.
---

# Coordinate agents

Follow the user’s explicit choices and project-specific rules first. Protect the weekly usage budget and main context.

## Choose the model and effort

Choose by the hardest judgment in the assignment. Use the lightest model that can make it reliably. Use `high` effort for difficult reasoning and consequential reviews, subject to the role settings below. If a model is unavailable, choose a capable substitute.

| Model | Assignments |
| --- | --- |
| Luna (`gpt-6-luna`, `max`) | Gather evidence at scale, map callers, sift logs, collect sources, and monitor output that needs interpretation. Return locations and evidence for the parent. |
| Terra (`gpt-6.1-terra`, `high`) | Apply a known procedure, inspect screenshots, reproduce UI issues, analyze routine results, or make localized changes with clear checks. |
| Sol (`gpt-6.2-sol`) | Own implementation once the desired behavior is clear. Trace difficult bugs, plan changes across modules, design tests, and review correctness and reproducibility. |
| Astra (`gpt-6.3-astra`) | Resolve open research or architecture questions, design experiments, interpret surprising results, and evaluate consequential claims or expensive plans. |

## Delegate and integrate

- The main session defines the goal, constraints, decision rules, and escalation points. Give each agent one outcome, relevant context, file ownership or read-only scope, acceptance checks, and a stopping point. Ask for concise evidence, deviations, and unresolved issues. Have the agent flag a faulty spec before building around it.
- For substantial implementation, give Sol ownership through tests, review coordination, fixes, and documentation. Let Sol arrange a runner and independent reviewer when available. The main session can assign them directly if nested delegation is unavailable.
- Give Luna bounded execution or monitoring work with explicit conditions for continuing, repeating, or stopping. Have Luna verify completion and return evidence locations. Automate mechanical checks and keep raw logs and bulk results out of the main context.
- Use `fork_turns="none"` for independent reviews and explicit model or effort choices. Pass the relevant constraints in the brief. Parallelize independent tasks. Use separate Git worktrees for concurrent writers or serialize edits.
- Wait for completion notifications. Avoid polling, shadow implementation, and routine inspection of intermediate results. Ask agents to interrupt for a blocker, faulty assumption, unplanned decision, or required handoff such as a pre-launch commit. Cancel obsolete work and reuse the original agent for focused fixes. If a correction fails, reassess the spec or escalate with the evidence.
- The parent handles branches, staging, commits, and pushes. Inspect the integrated diff, check deviations, and run the acceptance checks. Validate against known results or real usage where possible. Expand the investigation when a discrepancy or material risk warrants it.

## Arrange an independent review

- Brief a fresh, read-only reviewer on the requirements, changes, checks, and known deviations. Withhold the author’s conclusions until the reviewer has formed a judgment. Request prioritized findings backed by reproductions or specific evidence.
- For subtle or consequential judgments, choose a reviewer at least as capable as the author. Prefer Astra for consequential Sol work and a fresh Astra for Astra’s work. A fresh Sol can review ordinary Sol implementation. A lighter reviewer at `high` effort or above can check a specific, verifiable question. Escalate unresolved judgments to a peer or stronger model. Report the gap if the needed review is unavailable.
- Verify findings, add regression coverage for bugs existing checks missed, and request another review when fixes materially change behavior or design.

## Hand off a main-model switch

Name the recommended model and effort, explain why, and provide the next action and any live jobs or pending checks. End the turn with the handoff so the user can switch before the next phase begins.
