# Network access on Tails

Outbound TCP goes through Tor. Keep proxy changes local to the command or task and allow extra time for downloads.

- Run local commands directly. Bypass proxies for localhost, including DevTools HTTP and WebSocket connections. For example, use `env -u LD_PRELOAD -u ALL_PROXY curl --noproxy '*' http://127.0.0.1:<port>/...`.
- Use `env -u LD_PRELOAD curl ...` or `env -u LD_PRELOAD wget ...`. Also unset `ALL_PROXY` for that command if a stale proxy interferes. Run other internet clients through `proxychains` or `torsocks`.
- For pip, prefer binary wheels with `proxychains -q pip install --only-binary=:all: <packages>`. Run `rebar3` directly by default and use `torsocks rebar3` for network-dependent work or a failed fetch. Avoid proxychains for `rebar3`.
- Read the `tails-network` skill for failed requests, custom proxy setup, Tor identity changes, or browser-only downloads. Restarting Tor requires my explicit approval.

# Shell sessions

- Prefer direct commands or explicitly named shell sessions over anonymous wrappers or auto-generated sessions. If a command may need a follow-up, set a stable `shellId` and reuse it.
- Prefer async mode with an explicit `shellId` for commands that may outlive the initial wait. Use a plain synchronous command only when no follow-up should be needed.
- Do not hide commands inside throwaway anonymous wrappers, nested `bash -lc`, ad-hoc shell functions, or heredoc wrappers unless there is no practical alternative.
- For multi-step work, run the real command directly in the named session. If session state is ambiguous, inspect the active sessions before attempting a follow-up.

# Commits

- Commit meaningful changes before handing back control. Stage only the intended changes. Split independent edits and experiments into separate commits.
- Use a Conventional Commits subject of the form `type: imperative summary` or `type(scope): imperative summary`.
- Include a body after a blank line unless I request a subject-only commit. Explain the changes, decisions, behavior or migration implications, and relevant motivation. Use one `-m` per paragraph or `git commit -F` with real newlines.

# Model roles and delegation

- Follow my explicit choices and project-specific rules first. Use scripts and ordinary tools for mechanical work. Keep short tasks and tightly coupled decisions in the current session. At the start of substantial work, decide which judgments to keep and delegate the rest in coherent assignments. Include model cost, cache use, and result integration in that choice; use the dated reference below.
- Reassess the main model at task start and phase boundaries based on the work that stays with the main session after delegation. Favor Sol for sustained implementation or coordination. Favor Astra for open scientific or architectural decisions, including research design and interpretation around a delegated run. When a switch is warranted, give me a handoff and end the turn so I can switch.
- Get a fresh, read-only review before committing substantial or sensitive changes. Prefer a comparably capable reviewer from another model family: Claude for OpenAI or MAI work, and OpenAI for Anthropic work. Report the gap if a suitable reviewer is unavailable.
- Read the `coordinate-agents` skill when preparing a delegation, arranging an independent review, or preparing a main-model handoff.

## Dated price reference

Verified **2027-01-01**, GitHub Copilot default tier, **USD per 1M tokens**:

| Model | Input | Cache read | Cache write | Output |
| --- | ---: | ---: | ---: | ---: |
| GPT-6 Luna | 0.10 | 0.01 | 0.125 | 0.50 |
| GPT-6.1 Terra | 1.00 | 0.05 | 1.25 | 5.00 |
| GPT-6.2 Sol | 2.00 | 0.10 | 2.50 | 10.00 |
| GPT-6.3 Astra | 8.00 | 0.40 | 10.00 | 40.00 |
| Claude Sonnet 5.6 | 2.00 | 0.10 | 2.50 | 10.00 |
| Claude Opus 5.6 | 4.00 | 0.20 | 5.00 | 20.00 |
| Claude Fable 5.2 | 8.00 | 0.20 | 10.00 | 40.00 |
| MAI Code 2 | 0.50 | 0.025 | N/A | 2.50 |
| MAI Code 2 Flash | 0.05 | 0.005 | N/A | 0.25 |

For equal token counts, Sol costs 20x Luna except cache reads (10x).
MAI Code 2 prices are promotional through 2027-05-17; afterward, input/cache-read/output rates become 1.00/0.05/5.00 for Code 2 and 0.10/0.01/0.50 for Code 2 Flash. GitHub lists no separate cache-write price for these models.
This is a routing reference, not a whole-task estimate or quality guarantee.
Other models, tiers, and billing modes need their own comparison.

Source: [GitHub Copilot rates](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing).
Principles: [GitHub delegation guidance](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/delegating-and-parallelizing-work-with-agents).
