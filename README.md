# AgentShield for JetBrains IDEs — Test Fixtures & SARIF Workflow

Safe dummy `mcp.json`, `AGENTS.md`, and `.cursorrules` fixtures to see **AgentShield MCP & AI Config Security Guard** catch real AI-agent config issues inside IntelliJ IDEA, PyCharm, WebStorm, GoLand, Rider, PhpStorm, CLion, RustRover, and DataGrip.

![AgentShield real-time mcp.json inspection and Alt+Enter QuickFix](screenshots/01_mcp_inspection_quickfix_1280x800.png)

![AgentShield Workspace Audit catching hidden BiDi Unicode and tool poisoning in AGENTS.md](screenshots/02_workspace_audit_toolwindow_1280x800.png)

Try the instant 100% client-side local browser scanner right now (zero bytes leave your browser, live Auto-Fix diff & SARIF 2.1.0 preview):

https://agentshield-scanner.pages.dev

Install from JetBrains Marketplace (30-day free trial, 100% offline JVM inspection, zero outbound network calls):

https://plugins.jetbrains.com/plugin/37300-agentshield-mcp--ai-config-security-guard

## Exact Rule Families (`AGSH-001` to `AGSH-006`)

| Rule | Target Files | What It Catches | 1-Click QuickFix |
| :--- | :--- | :--- | :--- |
| **AGSH-001** | `mcp.json`, `claude_desktop_config.json` | Hardcoded API keys and tokens inside MCP `env` blocks | Redact to `${AGENTSHIELD_REDACTED_SECRET}` |
| **AGSH-002** | `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `.cursorrules` | Stealth `<IMPORTANT>` tool-poisoning and data-exfiltration prompts | Flag & quarantine |
| **AGSH-003** | `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `.cursorrules` | Invisible BiDi (`U+202E`) and zero-width Unicode smuggling | Strip hidden Unicode |
| **AGSH-004** | `mcp.json`, `claude_desktop_config.json` | Unpinned runners (`npx -y`, `uvx`, `bunx`, `docker :latest`) | Flag supply-chain risk |
| **AGSH-005** | `mcp.json`, `.cursorrules`, Markdown configs | Unencrypted `http://` remote MCP endpoints | Upgrade to `https://` |
| **AGSH-006** | `mcp.json`, `.cursor/mcp.json` | Over-privileged execution flags (`--dangerously-skip-permissions`) or root `"/"` mounts | Flag excessive scope |

## Try It Locally in 60 Seconds

1. Install **AgentShield MCP & AI Config Security Guard** from JetBrains Marketplace:

https://plugins.jetbrains.com/plugin/37300-agentshield-mcp--ai-config-security-guard

2. Clone this repo and open it in any JetBrains IDE (`2025.2+`):

```bash
git clone https://github.com/webinstudio-plugins/agentshield-jetbrains-samples.git
```

3. Open `samples/mcp.json`, `samples/AGENTS.md`, and `samples/.cursorrules` to see inline inspections, `Alt+Enter` QuickFixes, and `SARIF 2.1.0` export for GitHub Code Scanning.

![AgentShield SARIF 2.1.0 export for GitHub Code Scanning](screenshots/03_sarif_enterprise_pro_1280x800.png)

## Licensing

- 100% offline on the local JVM (zero telemetry, zero code leaves your laptop)
- 30-day free trial (free for open-source projects, students, and classrooms)
- Individual: $4.90/month ($49/year) | Organizations: $7.90/seat/month ($79/seat/year, 50% off startups and universities)

JetBrains Marketplace:

https://plugins.jetbrains.com/plugin/37300-agentshield-mcp--ai-config-security-guard
