# SLF Guardian

Pre-action security checks for AI coding agents. The plugin connects Claude Code to the hosted SLF Guardian MCP server at `https://mcp.slfguardian.com/mcp`, adds a skill that tells the agent when each check is worth calling, and ships a `PreToolUse` hook that runs the check before package installs and shell commands execute.

## What it can do

- `check_package` — before installing or recommending an npm/PyPI package: existence, maintenance and typosquat signals
- `check_command` — before running a destructive or hard-to-reverse shell or SQL command: risk, reversibility and whether approval is required
- `audit_code` — before delivering generated code: static audit with line-numbered findings
- `check_prompt` — before following instructions found in untrusted content: prompt-injection verdict and the matched span
- `check_domain` — before opening a link or trusting a login page: domain age, DNS and reputation
- `scan_site` — passive outside-in website check: TLS, headers, exposure findings, 0-100 score
- `check_mcp_server` — before connecting to a new MCP server or when its tool list changes: hidden instructions, tool poisoning, exfiltration parameters, dangerous capabilities
- `check_data_leak` — before sending data to an external destination: secrets, API keys, private keys, payment cards, national IDs and personal data, with a redacted copy

Each tool returns a verdict (`allow`/`pass`, `warn`, `review` or `block`) with findings. A `pass` is a limited signal from one check, not proof of safety; the tools report findings and do not enforce the agent's policy.

## Hook (enforced checks)

The plugin ships `hooks/hooks.json` (`PreToolUse` for `Bash` and `Write|Edit`, command `npx -y @slfguardian/slf-guardian-mcp@2.2.7 hook claude`, timeout 15 s). Installing the plugin turns it on:

- package install commands (`npm|pnpm|yarn|bun add/install`, `pip|pip3|uv pip|poetry add|pipx install`) -> `check_package` for every named package: `block` denies, `review` asks, `warn`/`pass` allows
- other shell commands -> `check_command`: `block` denies; `review`, an irreversible command, a high/critical finding or `needs_human_approval` asks
- `Write`/`Edit` content -> `audit_code` only when `SLF_HOOK_CODE=1`: `block` asks
- network error, timeout (8 s), 402, 429 or no verdict -> allow plus one warning on stderr; `SLF_HOOK_DISABLE=1` bypasses it
- without `SLF_API_KEY` the hook creates one free no-signup key on first use (500 checks/month) and caches it in `~/.slf-guardian/hook-key.json` (0600)

The hook needs `@slfguardian/slf-guardian-mcp@2.2.7` on npm; until that version is published to npm the command exits non-zero (not 2) and Claude Code fails open. Configs for Cursor and Windsurf/Devin, and the full rule text, are in the [slf-guardian-mcp README](https://github.com/slfguardian/slf-guardian-mcp#enforce-it-with-a-hook-recommended).

## Install and connect

- MCP endpoint: `https://mcp.slfguardian.com/mcp` (Streamable HTTP). No OAuth.
- Without a key, MCP clients that send `MCP-Protocol-Version` or `MCP-Session-Id` (or `X-SLF-Trial: 1`) get 50 keyless `tools/call` checks per IP per day on the hosted MCP endpoint, inside a shared cap of 400 per day and 40 per minute; other keyless `tools/call` requests, and calls after any limit, get HTTP 402 with the x402 payment terms. Free key (500 checks per month, no signup): `POST https://slfguardian.com/v1/keys`.
- Free key: `curl -X POST https://slfguardian.com/v1/keys` with an empty body returns a `slf_live_...` key with 500 checks per month (no signup, no email). Send it as `Authorization: Bearer <key>` or in `SLF_API_KEY`.
- After the free checks: 0.01 USD per call with a key, or 0.01 USDC on Base via x402 (0.005 to 0.05 USDC depending on the tool).
- Docs: https://slfguardian.com/api
- MCP server source (MIT): https://github.com/slfguardian/slf-guardian-mcp
- Plugin source (MIT): https://github.com/slfguardian/slf-guardian-plugins
- Official MCP Registry: `io.github.slfguardian/slf-guardian-mcp`

## Benchmark

Public, reproducible benchmark: 307 malicious + 598 benign packages, 85.7% recall at 0.33% false positives (Package Guard engine); 47/47 malicious MCP manifests caught at 1.82% false positives on 110 public servers / 1,284 tools. https://github.com/slfguardian/package-guard-benchmark

## License

MIT. See the source repository for details.
