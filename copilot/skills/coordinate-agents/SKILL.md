---
name: coordinate-agents
description: Prepare and coordinate a Copilot CLI subagent assignment, arrange an independent review, or hand off to a different main model after deciding a switch is needed.
---

# Coordinate agents

Follow the user's explicit choices and project-specific rules first. Protect the usage budget and main context.

## Choose the model and effort

Choose by the hardest judgment in the assignment. Use the lightest model that can make it reliably. Account for model cost, cache use, launch context, and result integration rather than optimizing token rates in isolation. Use `high` effort for difficult reasoning and consequential reviews unless a different level is justified.

| Model | Assignments |
| --- | --- |
| GPT-6 Luna (`gpt-6-luna`, `max`) | Gather evidence at scale, map callers, sift logs, collect sources, and monitor bounded output that needs interpretation. |
| MAI Code 2 Flash (`mai-code-2-flash`) | Handle low-risk, bounded mechanical work where the cheapest available model is sufficient. |
| GPT-6.1 Terra (`gpt-6.1-terra`, `high`) | Apply a known procedure, inspect screenshots, reproduce UI issues, analyze routine results, or make localized changes with clear checks. |
| MAI Code 2 (`mai-code-2`) | Do cost-sensitive implementation or review with a clear specification and bounded judgment. Recheck its suitability when promotional pricing expires. |
| GPT-6.2 Sol (`gpt-6.2-sol`) or Claude Sonnet 5.5 (`claude-sonnet-5.5`) | Own implementation once the desired behavior is clear. Trace difficult bugs, plan changes across modules, design tests, and review correctness and reproducibility. |
| GPT-6.3 Astra (`gpt-6.3-astra`), Claude Opus 5.5 (`claude-opus-5.5`), or Claude Fable 5.2 (`claude-fable-5.2`) | Resolve open research or architecture questions, design experiments, interpret surprising results, and evaluate consequential claims or expensive plans. |

If a model is unavailable, choose a capable substitute. Check configured subagent defaults before overriding them, and do not delegate merely because a different model has a lower per-token price.

## Delegate and integrate

- The main session defines the goal, constraints, decision rules, and escalation points. Give each agent one outcome, relevant context, file ownership or read-only scope, acceptance checks, and a stopping point. Ask for concise evidence, deviations, and unresolved issues. Have the agent flag a faulty spec before building around it.
- For implementation, use a `general-purpose` agent when the behavior and checks are clear, and retain scope through tests, fixes, and documentation. Use `explore` for bounded read-only discovery and `research` when external source verification is required.
- Give lightweight agents bounded execution or monitoring work with explicit conditions for continuing, repeating, or stopping. Have them verify completion and return evidence locations. Automate mechanical checks and keep raw logs and bulk results out of the main context.
- Use fresh agents for independent reviews. Pass the relevant constraints in the brief, but withhold the author's conclusions until the reviewer has formed a judgment. Parallelize independent read-only tasks. Separate concurrent writers into worktrees or serialize edits.
- Wait for completion notifications. Avoid polling, shadow implementation, and routine inspection of intermediate results. Ask agents to interrupt for a blocker, faulty assumption, unplanned decision, or required handoff such as a pre-launch commit. Cancel obsolete work and reuse the original agent for focused fixes. If a correction fails, reassess the specification or escalate with the evidence.
- The parent handles branches, staging, commits, and pushes. Inspect the integrated diff, check deviations, and run the acceptance checks. Validate against known results or real usage where possible. Expand the investigation when a discrepancy or material risk warrants it.

## Arrange an independent review

- Use `code-review` for ordinary branch or worktree changes. Use `security-review` for an explicit vulnerability review, and `rubber-duck` for plans or consequential design judgments. For a narrow reproducible question, a lighter capable reviewer may be sufficient.
- Brief a fresh read-only reviewer on the requirements, changes, checks, and known deviations. Request prioritized findings backed by reproductions or specific evidence.
- For subtle or consequential judgments, choose a reviewer at least as capable as the author. Prefer Astra, Opus, or Fable for consequential Sol or Sonnet work, and a fresh strong model for strong-model work. Escalate unresolved judgments rather than averaging conflicting opinions.
- Verify findings, add regression coverage for bugs existing checks missed, and request another review when fixes materially change behavior or design.

## Hand off a main-model switch

Name the recommended model and effort, explain why, and provide the next action and any live jobs or pending checks. End the turn with a `/model <model-id>` handoff when the user must switch before the next phase begins.
