---
name: tails-network
description: Configure a task-local Tor proxy, recover from failed network requests, request a new Tor identity, or download files through a browser session on Tails.
---

# Network access on Tails

Follow the user-level `AGENTS.md` defaults for routine commands and localhost access.

## Failed requests

Retry transient failures with bounded backoff. Treat HTTP 403 as an access failure. Leave the resource’s existence unresolved and avoid repeating the blocked request.

If the default SOCKS4 route is blocked, try a task-local SOCKS5 configuration with `env -u LD_PRELOAD proxychains -q -f <config> <client> ...`. Replace `codex-task` with a non-secret task label. Keep both stream-isolation labels fixed for the batch.

```text
strict_chain
proxy_dns
tcp_read_time_out 15000
tcp_connect_time_out 10000

[ProxyList]
socks5 127.0.0.1 9050 codex-task download
```

If a new Tor identity is needed, request `NEWNYM` through authorized access. If the control socket or cookie is inaccessible, ask the user to run `sudo ~/bin/new-tor-identity` in the administrator terminal. Respect cookie permissions and privilege boundaries. Reconnect affected clients and verify access to the service. Restarting Tor disrupts other users and requires the user’s explicit approval.

When a direct file download fails or the file requires a browser session, follow [Browser downloads](references/browser-downloads.md).
