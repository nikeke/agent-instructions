# Network access on Tails

Outbound TCP goes through Tor. Keep proxy changes local to the command or task and allow extra time for downloads.

- Run local commands directly. Bypass proxies for localhost, including DevTools HTTP and WebSocket connections. For example, use `env -u LD_PRELOAD -u ALL_PROXY curl --noproxy '*' http://127.0.0.1:<port>/...`.
- Use `env -u LD_PRELOAD curl ...` or `env -u LD_PRELOAD wget ...`. Also unset `ALL_PROXY` for that command if a stale proxy interferes. Run other internet clients through `proxychains` or `torsocks`.
- For pip, prefer binary wheels with `proxychains -q pip install --only-binary=:all: <packages>`. Run `rebar3` directly by default and use `torsocks rebar3` for network-dependent work or a failed fetch. Avoid proxychains for `rebar3`.
- Read `$tails-network` for failed requests, custom proxy setup, Tor identity changes, or browser-only downloads. Restarting Tor requires my explicit approval.

# Commits

- Commit meaningful changes before handing back control. Stage only the intended changes. Split independent edits and experiments into separate commits.
- Use a Conventional Commits subject of the form `type: imperative summary` or `type(scope): imperative summary`.
- Include a body after a blank line unless I request a subject-only commit. Explain the changes, decisions, behavior or migration implications, and relevant motivation. Use one `-m` per paragraph or `git commit -F` with real newlines.

# Model roles and delegation

- Follow my explicit choices and project-specific rules first. Use scripts and ordinary tools for mechanical work. Keep short tasks and tightly coupled decisions in the current session. For substantial work, delegate self-contained assignments when the benefit outweighs briefing and integration costs.
- Reassess the main model at task start and phase boundaries based on the work that stays with the main session after delegation. Favor Sol for sustained implementation or coordination. Favor Astra for open scientific or architectural decisions, including research design and interpretation around a delegated run. When a switch is warranted, give me a handoff and end the turn so I can switch.
- Get a fresh, read-only review before committing substantial or sensitive changes. Report the gap if a suitable reviewer is unavailable.
- Read `$coordinate-agents` when preparing a delegation, arranging an independent review, or preparing a main-model handoff.
