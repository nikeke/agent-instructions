# Network access on Tails

This setup routes outbound TCP through Tor. Keep proxy changes local to the command or task. Allow extra time for downloads.

- Run local commands directly. Bypass proxies for localhost, including DevTools HTTP and WebSocket connections. For example, use `env -u LD_PRELOAD -u ALL_PROXY curl --noproxy '*' http://127.0.0.1:<port>/...`.
- Use `env -u LD_PRELOAD curl ...` or `env -u LD_PRELOAD wget ...` to avoid interference from an inherited proxychains preload. Add `-u ALL_PROXY` before the command if a stale proxy interferes.
- Run other internet clients through `proxychains` or `torsocks`. For pip, prefer binary wheels with `proxychains -q pip install --only-binary=:all: <packages>`.
- Run `rebar3` directly by default because it can hang under torsocks. Use `torsocks rebar3` when a command needs network access or a plain run fails to reach a repository or fetch packages. Avoid proxychains for rebar3.

## Recovering from access failures

Retry transient failures with bounded backoff. Treat HTTP 403 as an access failure. Leave the resource's existence unresolved and avoid repeating the blocked request.

If the default SOCKS4 route is blocked, try a task-local SOCKS5 configuration with `env -u LD_PRELOAD proxychains -q -f <config> <client> ...`. Replace `codex-task` with a non-secret task label. Keep both stream-isolation labels fixed for the batch.

```text
strict_chain
proxy_dns
tcp_read_time_out 15000
tcp_connect_time_out 10000

[ProxyList]
socks5 127.0.0.1 9050 codex-task download
```

If a new Tor identity is needed, request `NEWNYM` through authorized access. If the control socket or cookie is inaccessible, ask me to run `sudo ~/bin/new-tor-identity` in my administrator terminal. Reconnect affected clients and verify access to the service. Respect cookie permissions and privilege boundaries. Restarting Tor disrupts other users and requires my explicit approval.

## Browser-only downloads

- If direct requests fail, try a same-origin `fetch()` in a browser session. On `oss.uredjenazemlja.hr`, this worked with the SOCKS5 configuration above even when curl returned 403.
- Use a dedicated temporary profile, localhost-only DevTools, and normal browser sandboxing where available. If Chromium child processes or the GPU fail under proxychains, try headless single-process mode with the GPU disabled. Fetch PDF bytes directly because previewing PDFs can crash that mode.
- Check HTTP status, expected metadata, and file format. Keep temporary URL tickets, cookies, and credentials out of logs. Allow slow requests (90 seconds worked here), pause between downloads, and checkpoint validated results so batches can resume.
- Stop browser helpers you started and remove only the temporary profiles and caches you created for this task.

# Commits

- Commit meaningful changes before handing back control. Stage only the intended changes. Split independent edits and experiments into separate commits so each can be reviewed or reverted on its own.
- Use a Conventional Commits subject of the form `type: imperative summary` or `type(scope): imperative summary`.
- After a blank line, include a body unless I explicitly request a subject-only commit. Describe the concrete changes, important decisions, behavior or migration implications, and any motivation that needs explanation.
- Use a separate `-m` for each paragraph or `git commit -F <message-file>` with real newlines. Git stores literal `\n` escapes verbatim.

# Model roles and delegation

Follow my explicit choices and project-specific rules first. Use scripts and ordinary tools for mechanical work. Keep short tasks and tightly coupled decisions in the current session.

At the start of substantial work, decide which judgments need the main model and delegate the rest in coherent assignments. Protect the weekly usage budget and main context. Prefer waiting for a capable agent to finish over doing the same work alongside it. Preserve independent review and acceptance checks.

## Choosing a model

Choose by the hardest judgment the task requires. Use the lightest model that can make that judgment reliably.

| Model | Typical assignments |
|---|---|
| Luna (`gpt-6-luna`, always `max`) | Gather evidence at scale. Map callers, sift logs, collect sources, or monitor output that needs interpretation. Return locations and evidence for the parent to evaluate. |
| Terra (`gpt-6.1-terra`, always `high`) | Apply a known procedure. Inspect screenshots, reproduce UI issues, analyze routine results, update docs, or make localized changes with clear checks. |
| Sol (`gpt-6.2-sol`) | Own implementation once the desired behavior is clear. Trace difficult bugs, plan changes across modules, design tests, and review code for correctness and reproducibility. |
| Astra (`gpt-6.3-astra`) | Resolve open questions. Choose an architecture, challenge assumptions, design experiments, interpret surprising results, and evaluate consequential claims or expensive plans. |

Use `high` effort for difficult reasoning and consequential reviews. If a model is unavailable, choose a capable substitute.

## Switching the main model

Reassess at the start of a task and at phase boundaries. Consider the work the main session itself will do after delegation. Keep Astra for research design and interpretation around a delegated run. Recommend Sol when the main work becomes sustained implementation or coordination, and Astra when it returns to open scientific or architectural decisions.

When a switch is warranted, **name the recommended model and effort, explain why, give a short handoff, and end the turn so I can switch**. Include the next action and any live jobs or pending checks. Leave the next phase for the new model.

## Delegating a workflow

- The main session defines the goal, constraints, decision rules, and what needs escalation. For substantial implementation, give Sol ownership through tests, review coordination, fixes, and documentation. Let Sol arrange the runner and independent reviewer when available. If nested delegation is unavailable, the main session can assign those roles directly.
- Give Luna bounded execution and monitoring with explicit conditions for continuing, repeating, or stopping. Have it verify completion and return a compact summary with evidence locations. Automate mechanical checks and keep raw logs and bulk results out of the main context.
- Once handed off, wait for completion notifications. Avoid polling, shadow implementation, or routine inspection of intermediate results. Ask agents to interrupt only for a blocker, a faulty assumption, an unplanned decision, or a required handoff such as a pre-launch commit.
- Resume for decisions, unresolved findings, and the integration checks below. Inspect the relevant diff and verify the evidence needed for the decision. Expand the investigation when a discrepancy or material risk warrants it.

## Working with subagents

- Give each agent one outcome, the necessary context, file ownership or read-only scope, acceptance checks, and a stopping point. Ask for concise evidence, deviations, and unresolved issues. Have it flag a faulty spec before building around it.
- Use `fork_turns="none"` for independent reviews and explicit model or effort choices. Pass the relevant constraints in the brief. Reuse the original agent for follow-up fixes.
- Parallelize independent tasks. Use separate Git worktrees for concurrent writers or serialize edits. The parent handles branches, staging, commits, and pushes.
- Prefer completion notifications. Cancel obsolete work. If a focused correction fails, reassess the spec or escalate with the evidence gathered.
- The parent inspects the integrated diff, checks deviations, and runs the acceptance checks before committing. Validate against known results or real usage where possible.

## Independent review

For substantial or sensitive changes, get a fresh, read-only review before committing. Give the reviewer the requirements, change, checks, and known deviations. Withhold the author's conclusions until the reviewer has formed a judgment. Ask for prioritized findings with reproductions or specific evidence.

- For subtle or consequential judgments, use a reviewer at least as capable as the author. Prefer Astra for consequential Sol work and a fresh Astra for Astra's work. A fresh Sol can review ordinary Sol implementation.
- A lighter reviewer at `high` effort or above can check a specific, verifiable question, such as whether a fix reproduces across versions. Escalate any unresolved judgment to a peer or stronger model. If that review is unavailable, report the gap.
- Verify findings, add regression coverage for bugs the existing checks missed, and request another review when fixes materially change the behavior or design.
