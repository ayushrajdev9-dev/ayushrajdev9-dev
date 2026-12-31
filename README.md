<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hud-hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hud-hero-light.svg" />
  <img alt="Ayush Rajdev [A2] — Cybersecurity, Full-Stack, Agent Infra &amp; Bare-Metal AI" src="./assets/hud-hero-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://a2cloud.qzz.io"><img src="https://img.shields.io/badge/A2_CLOUD-a2cloud.qzz.io-070C15?style=for-the-badge&labelColor=22D3EE&logo=cloudflare&logoColor=05080F" alt="A2 Cloud" /></a>
  <a href="https://ayushrajdev9-dev.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-live_site-070C15?style=for-the-badge&labelColor=34D399&logo=githubpages&logoColor=05080F" alt="Portfolio" /></a>
  <a href="https://ayush6909.dev"><img src="https://img.shields.io/badge/DOMAIN-ayush6909.dev-070C15?style=for-the-badge&labelColor=38BDF8&logo=googlechrome&logoColor=05080F" alt="ayush6909.dev" /></a>
  <a href="mailto:ayushrajdev9@gmail.com"><img src="https://img.shields.io/badge/UPLINK-email-070C15?style=for-the-badge&labelColor=A78BFA&logo=gmail&logoColor=05080F" alt="Email" /></a>
</p>

<br />

### // FLAGSHIP SYSTEMS

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ayushrajdev9-dev/wiretrace"><strong><code>01</code> wiretrace</strong></a> &nbsp;·&nbsp; <sub><code>Go</code> · <code>MCP</code> · <code>Sec</code></sub><br /><br />
      Agent-native HTTP traffic proxy, secret-redacted recorder, passive security auditor, replay engine, and MCP server in pure Go.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ayushrajdev9-dev/tracepoint"><strong><code>02</code> tracepoint</strong></a> &nbsp;·&nbsp; <sub><code>Python</code> · <code>MCP</code> · <code>Zero-Dep</code></sub><br /><br />
      Headless live runtime debugger and crash-snapshot MCP server for AI coding agents with built-in secret redaction.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ayushrajdev9-dev/a2llm"><strong><code>03</code> a2llm</strong></a> &nbsp;·&nbsp; <sub><code>C</code> · <code>Python</code> · <code>ESP32</code></sub><br /><br />
      From-scratch decoder-only Transformer (34K–14.5M arch, trained checkpoints up to 1M params) with an int8 inference engine for ESP32 / S3 / C3.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ayushrajdev9-dev/a2ui-skills"><strong><code>04</code> a2ui-skills</strong></a> &nbsp;·&nbsp; <sub><code>Skills</code> · <code>Python</code> · <code>MIT</code></sub><br /><br />
      Anti-slop UI design skill pack (<code>a2ui</code>, <code>a2ui-audit</code>, <code>a2ui-tokens</code>) for Antigravity, Claude Code, Codex, and Cursor.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ayushrajdev9-dev/mcp-budget"><strong><code>05</code> mcp-budget</strong></a> &nbsp;·&nbsp; <sub><code>Python</code> · <code>MCP</code> · <code>CI</code></sub><br /><br />
      Token-cost and context-bloat auditor for MCP server tool schemas. Enforces <code>--max-tokens</code> limits before tools crowd your prompt.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ayushrajdev9-dev/agent-guard"><strong><code>06</code> agent-guard</strong></a> &nbsp;·&nbsp; <sub><code>Python</code> · <code>AppSec</code> · <code>Zero-Dep</code></sub><br /><br />
      Scans and sanitizes <code>.claude/settings.local.json</code>, <code>.mcp.json</code>, <code>.cursor</code>, and <code>.gemini</code> for leaked keys and risky allow-rules.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ayushrajdev9-dev/agent-lease"><strong><code>07</code> agent-lease</strong></a> &nbsp;·&nbsp; <sub><code>Python</code> · <code>CLI</code> · <code>Zero-Dep</code></sub><br /><br />
      Atomic TTL file-lock coordinator so parallel Claude Code, Codex, OpenCode, and Antigravity sessions never collide.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ayushrajdev9-dev/pve-lab"><strong><code>08</code> pve-lab</strong></a> &nbsp;·&nbsp; <sub><code>Shell</code> · <code>Docker</code> · <code>LXC</code></sub><br /><br />
      Run Proxmox VE inside Docker and LXC containers for disposable homelab and security testbeds.
    </td>
  </tr>
</table>

<br />

### // SECURITY &amp; DEV CLI SUITE

| Module | Function | Profile |
| :--- | :--- | :--- |
| [**redactswap**](https://github.com/ayushrajdev9-dev/redactswap) | Reversible secret and PII redactor for LLM prompts, clipboard, and logs | `Zero-Dep · Offline` |
| [**lockdiff**](https://github.com/ayushrajdev9-dev/lockdiff) | Cross-ecosystem lockfile diff and supply-chain auditor (`npm`, `pip`, `cargo`, `go`) | `Zero-Dep · MIT` |
| [**envlint**](https://github.com/ayushrajdev9-dev/envlint) | `.env` contract validator and `.env.example` drift checker for Docker and CI | `Zero-Dep · MIT` |
| [**portdoc**](https://github.com/ayushrajdev9-dev/portdoc) | Local listening port, PID, and dev-server inspector with safe `--dry-run` cleanup | `Zero-Dep · MIT` |
| [**cmdexplain**](https://github.com/ayushrajdev9-dev/cmdexplain) | Offline shell command risk scorer and flag explainer before hitting Enter | `Zero-Dep · Offline` |

<br />

### // ARSENAL MATRIX

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hud-stack-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hud-stack-light.svg" />
  <img alt="Technical Arsenal Matrix: Languages, AI &amp; Agent Infra, Security &amp; Ops, Systems &amp; Web" src="./assets/hud-stack-dark.svg" width="100%" />
</picture>

<br />

### // TELEMETRY &amp; ACTIVITY

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hud-telemetry-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hud-telemetry-light.svg" />
  <img alt="Grid Telemetry: 15 public repos, 14 stars, 18+ contributions, Python / C / Go / Shell / HTML" src="./assets/hud-telemetry-dark.svg" width="100%" />
</picture>

<div align="center">
  <br />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=ayushrajdev9-dev&hide_border=true&border_radius=12&background=05080F&stroke=1E2E42&ring=22D3EE&fire=34D399&currStreakNum=F1F5F9&sideNums=F1F5F9&currStreakLabel=22D3EE&sideLabels=94A3B8&dates=64748B" alt="GitHub Contribution Streak" width="52%" />
</div>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hud-footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hud-footer-light.svg" />
  <img alt="A2 Node Active — Ayush Rajdev — MIT Licensed" src="./assets/hud-footer-dark.svg" width="100%" />
</picture>
