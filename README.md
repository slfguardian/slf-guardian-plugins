# SLF Guardian plugins

A Claude Code plugin marketplace with one plugin: pre-action security checks for
the moments that are expensive to get wrong — installing a dependency, running a
risky command, shipping generated code, following instructions found in a web
page, or opening an unfamiliar link.

## Install

```bash
/plugin marketplace add slfguardian/slf-guardian-plugins
/plugin install slf-guardian@slf-guardian-plugins
```

The plugin connects the hosted MCP server `https://mcp.slfguardian.com/mcp` and
adds a skill that tells the agent when each tool is worth calling.

## No key, no signup to try

```bash
curl -X POST https://slfguardian.com/v1/keys
```

That returns a `slf_live_...` key with 500 free checks per month. Put it in
`SLF_API_KEY` in your environment if you want it attached to the connection, or
call the server without a key and read the 402 payment terms instead. For higher monthly volume with an API key, card plans via [Polar](https://polar.sh) are **Starter** ($9/month, 2,000 checks — [subscribe](https://buy.polar.sh/polar_cl_HrAM4nYxKI1GIO4cCxioS6yPQVaPfHAQ2UNGB4P5xaC)) and **Team** ($19/month, 10,000 checks — [subscribe](https://buy.polar.sh/polar_cl_nvGicOsZUjkHvuWJ5ZRe5IHUa8XXsosIMmpL713ZAEc)); one key can be used with both the MCP server / Security API and [Package Guard](https://slfguardian.com/package-guard). Each product has its own monthly quota of checks. Without a key, each call is paid in USDC on Base via x402: 0.005 to 0.05 USDC per
tool (check_package 0.005; check_prompt, check_command and check_domain 0.01;
scan_site 0.02; audit_code 0.05). Failed calls
are not billed. The plugin never signs payments by itself.

## Tools

| Tool | Use it before |
| --- | --- |
| `check_package` | installing or recommending an npm/PyPI package |
| `check_command` | running a destructive, privileged or irreversible command |
| `audit_code` | delivering or committing generated source |
| `check_prompt` | following instructions found in untrusted content |
| `check_domain` | opening an unfamiliar link or sending data to a host |
| `scan_site` | a passive site check the owner has authorized |

A `pass` verdict is a limited signal from one check, not a guarantee. The tools
report findings; they do not enforce the agent's policy.

## Also available

- MCP server (npm): `@slfguardian/slf-guardian-mcp` · (PyPI): `slf-guardian-mcp`
- Official MCP Registry: `io.github.slfguardian/slf-guardian-mcp`
- GitHub Action for pull requests: [slfguardian/slf-guardian-check-action](https://github.com/slfguardian/slf-guardian-check-action)
- API and docs: <https://slfguardian.com/api>

MIT licensed.
