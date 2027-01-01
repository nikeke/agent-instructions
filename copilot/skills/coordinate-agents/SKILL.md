---
name: coordinate-agents
description: Prepare and coordinate an actual subagent assignment, arrange an independent review, or hand off to a different main model after deciding a switch is needed.
---

# Coordinate agents

Follow the user’s explicit choices and project-specific rules first. Protect the usage budget and main context.

## Choose the model and effort

Choose by the hardest judgment in the assignment. Use the lightest model that can make it reliably. Use `high` effort for difficult reasoning and consequential reviews, subject to the role settings below. If a model is unavailable, choose a capable substitute.

| Model | Assignments |
| --- | --- |
| Luna (`gpt-6-luna`, `max`) | Gather evidence at scale, map callers, sift logs, collect sources, and monitor output that needs interpretation. Return locations and evidence for the parent. |
| MAI Code Flash (`mai-code-2-flash`, `max`) | Run low-risk, bounded tasks with explicit checks that need little interpretation. |
| Terra (`gpt-6.1-terra`, `high`) | Apply a known procedure, inspect screenshots, reproduce UI issues, analyze routine results, or make localized changes with clear checks. |
| MAI Code (`mai-code-2`, `high`) | Do cost-sensitive implementation or review when the specification and acceptance checks are clear. |
| Sol (`gpt-6.2-sol`); Sonnet (`claude-sonnet-5.6`) as an implementation fallback | Own implementation once the desired behavior is clear. Trace difficult bugs, plan changes across modules, design tests, and review correctness and reproducibility. |
| Astra (`gpt-6.3-astra`) or Opus (`claude-opus-5.6`) | Resolve open research or architecture questions, design experiments, interpret surprising results, and evaluate consequential claims or expensive plans. |

## Delegate and integrate

- The main session defines the goal, constraints, decision rules, and escalation points. Give each agent one outcome, relevant context, file ownership or read-only scope, acceptance checks, and a stopping point. Ask for concise evidence, deviations, and unresolved issues. Have the agent flag a faulty spec before building around it.
- For substantial implementation, prefer Sol over Sonnet, even when the main session already uses Sol. Keep one owner through tests, fixes, and documentation. The owner may delegate distinct subtasks, not the whole assignment. The owner arranges independent review if nested delegation is available; otherwise the main session does.
- Give Luna or MAI Code Flash bounded execution or monitoring work with explicit conditions for continuing, repeating, or stopping. Have the agent verify completion and return evidence locations. Automate mechanical checks and keep raw logs and bulk results out of the main context.
- Use fresh agents for independent reviews and explicit model or effort choices. Pass the relevant constraints in the brief. Parallelize independent tasks. Use separate Git worktrees for concurrent writers or serialize edits.
- Wait for completion notifications. Avoid polling, shadow implementation, and routine inspection of intermediate results. Ask agents to interrupt for a blocker, faulty assumption, unplanned decision, or required handoff such as a pre-launch commit. Cancel obsolete work and reuse the original agent for focused fixes. If a correction fails, reassess the spec or escalate with the evidence.
- The main session handles branches, staging, commits, and pushes. Inspect the integrated diff and reported deviations. Run acceptance checks, reusing verified results only where integration cannot affect them. Validate against known results or real usage where possible.

## Arrange an independent review

- Brief a fresh, read-only reviewer on the requirements, exact diff, checks, and known deviations. Withhold the author’s conclusions until the reviewer has formed a judgment. Request prioritized findings backed by reproductions or specific evidence.
- Prefer a comparably capable reviewer from a different model family than the author. This preference does not apply to selecting the implementer.
- For subtle or consequential judgments, choose a reviewer at least as capable as the author. Prefer Opus for consequential OpenAI or MAI work and Astra for consequential Claude work. Sol and Sonnet can review each other’s ordinary implementation. A lighter reviewer at `high` effort or above can check a specific, verifiable question. Escalate unresolved judgments to a peer or stronger model.
- Verify findings and add regression coverage for bugs existing checks missed. Request another review if fixes or integration materially change behavior or design.

## Hand off a main-model switch

Name the recommended model and effort, explain why, and provide the next action and any live jobs or pending checks. End the turn with the handoff so the user can switch before the next phase begins.
