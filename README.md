# PromptAudit Open Source

**Client-side data masking, secret scanning and zero-knowledge privacy tooling for AI agent workflows.**

PromptAudit open-source tools give developers and security teams local, verifiable control over what data leaves their workstations when interacting with LLMs and AI coding assistants.

---

### Core Repositories

| Repository | Purpose | Stack | Status |
| :--- | :--- | :--- | :--- |
| [**`PromptAudit-SaaS/mcp`**](https://github.com/PromptAudit-SaaS/mcp) | **Zero-dependency stdio MCP server & CLI.** Connects to Cursor, Claude Desktop, and Claude Code for local, reversible PII and secret masking before prompts leave your machine. | TypeScript / Node.js 18+ (zero dependencies) | [![npm](https://img.shields.io/npm/v/@promptaudit/mcp.svg)](https://www.npmjs.com/package/@promptaudit/mcp) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/PromptAudit-SaaS/mcp/blob/main/LICENSE) |
| [**`PromptAudit-SaaS/shield`**](https://github.com/PromptAudit-SaaS/shield) | **Local masking engine.** Bounded provider facades and reversible text/JSON handling for TypeScript (zero runtime dependencies) | [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/PromptAudit-SaaS/shield/blob/main/LICENSE) |

---

### Architecture & Principles

1. **Zero Runtime Egress:** All masking, tokenization, and scanning run strictly inside your local Node process. No telemetry, no background calls, no remote endpoints.
2. **Checksum-Verified Detection:** IBANs (mod-97), payment cards (Luhn algorithm), and routing numbers are validated mathematically before masking to eliminate false positives on arbitrary numbers.
3. **Reversible In-Memory Round-Trips:** Placeholder-to-original mappings live exclusively in ephemeral process memory. Restoring brings original values back to the local client once the model responds.
4. **Permissive MIT Licensing:** Free for individual developers, startups, and enterprise teams to inspect, test, and integrate into automated workflows.

---

### Quick Start (CLI & MCP)

Mask sensitive text in your terminal with zero installation:

```bash
npx @promptaudit/mcp@0.2.1 mask path/to/file.txt
```

Connect to **Cursor** or **Claude Desktop**:

```bash
npx @promptaudit/mcp@0.2.1 init --client cursor
npx @promptaudit/mcp@0.2.1 init --client claude
```

---

### Enterprise & Platform Context

PromptAudit Open Source tools are independent MIT implementations maintained by [PromptAudit](https://promptaudit.ch) (Switzerland). 

For enterprise compliance requirements—including managed browser extension rollouts (PromptAudit Guard), sealed WORM audit logs, PromptAudit Ingress Protection, and zero-knowledge client vaults—visit [promptaudit.ch](https://promptaudit.ch).
