# Browser downloads on Tails

- Try a same-origin `fetch()` in a browser session when direct requests fail or the file requires browser access. On `oss.uredjenazemlja.hr`, this worked with the task-local SOCKS5 configuration in [the Tails skill](../SKILL.md) when curl returned 403.
- Use a dedicated temporary profile, localhost-only DevTools, and normal browser sandboxing where available. Bypass proxies for localhost DevTools HTTP and WebSocket connections. If Chromium child processes or the GPU fail under proxychains, try headless single-process mode with the GPU disabled. Fetch PDF bytes directly because previews can crash that mode.
- Check HTTP status, expected metadata, and file format. Keep temporary URL tickets, cookies, and credentials out of logs. Allow slow requests. Allowing 90 seconds worked in the earlier download batch. Pause between downloads and checkpoint validated results so batches can resume.
- Stop the browser helpers you started and remove only the temporary profiles and caches you created for the task.
