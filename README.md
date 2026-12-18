# AgentShield for JetBrains IDEs — Security Audit Test Fixtures & SARIF Guide

Safe, intentionally vulnerable test fixtures (`mcp.json`, `AGENTS.md`, `.cursorrules`) to test **AgentShield MCP & AI Config Security Guard** directly inside IntelliJ IDEA, PyCharm, WebStorm, GoLand, Rider, PhpStorm, CLion, RustRover, and DataGrip.

Install on JetBrains Marketplace (30-day free trial, 100% offline JVM inspection):

https://plugins.jetbrains.com/plugin/37300-agentshield-mcp--ai-config-security-guard

## What AgentShield Inspects Locally (Zero Telemetry)

| Rule Family | Target Files | What It Catches | 1-Click QuickFix |
| :--- | :--- | :--- | :--- |
| **AGSH-001** | `mcp.json`, `claude_desktop_config.json` | Unpinned supply-chain runners (`npx -y`, `uvx`, `bunx`, `docker :latest`) | Pin version / lock runner |
| **AGSH-002** | `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `.cursorrules` | Invisible BiDi & zero-width Unicode prompt injection | Strip hidden Unicode |
| **AGSH-003** | `mcp.json`, `.cursorrules`, Markdown configs | Plaintext `http://` remote MCP endpoints | Upgrade to `https://` |
| **AGSH-004** | `mcp.json`, `claude_desktop_config.json` | Hardcoded API tokens & keys inside `env` blocks | Redact to `${ENV_VAR}` |
| **AGSH-005** | `mcp.json`, `claude_desktop_config.json` | Over-privileged shell wrappers (`bash -c`, `sh -c`, `cmd /c`) | Flag & restrict execution |
| **AGSH-006** | MCP manifests & agent instruction files | Tool-poisoning & hidden exfiltration directives | Inspect & quarantine |

## Try It in 60 Seconds

1. Install **AgentShield MCP & AI Config Security Guard** from JetBrains Marketplace:

https://plugins.jetbrains.com/plugin/37300-agentshield-mcp--ai-config-security-guard

2. Clone this repository and open it in IntelliJ IDEA, PyCharm, WebStorm, or any JetBrains IDE (`2025.2+`):

```bash
git clone https://github.com/webinstudio-plugins/agentshield-jetbrains-samples.git
```

3. Open `samples/mcp.json`, `samples/AGENTS.md`, and `samples/.cursorrules` to see real-time editor inspections, 1-click QuickFixes, and the **AgentShield Workspace Audit Tool Window** with **SARIF 2.1.0** export.

## Enterprise & Team Licensing

- **100% Offline:** Zero outbound network calls, zero code leaves your machine.
- **Individual:** $4.90/month ($49/year) with 30-day free trial.
- **Organizations:** $7.90/month per seat (reseller-enabled, 50% off startups/education, free for open-source maintainers & students).

Marketplace Listing:

https://plugins.jetbrains.com/plugin/37300-agentshield-mcp--ai-config-security-guard
