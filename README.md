# Brutal Product Audit

**Brutal Product Audit 2.0 — Build the right product. Build it right. Prove it works.**

A skeptical, evidence-first product intelligence skill in Indonesian Gen Z voice, for ideas, MVPs, pilots, live software and scale. Unlike Design Roast (visual and cognitive UX), it acts as virtual CPO, business analyst, architect and QA lead: challenge value, product logic, delivery and release readiness.
- Product discovery, JTBD, market and competitor validation, MVP and feature cutline.
- Domain-specific capability audit for CRM, POS, properties, finance, e-commerce, project/QA, HR, education, B2B SaaS, marketplace, internal systems and AI/MCP.
- Business rules, edge cases, UI → API → data, permissions, architecture, data integrity and security.
- AI/agent usefulness, evals, MCP permissions, safety, cost, retry, observability, manual fallback.
- Business model, pricing hypotheses, unit economics, onboarding, activation, retention, support and operability.
- Stage-aware weighted score, evidence coverage, P0–P3, backlog with acceptance criteria, and separate go/no-go gate.

Modes: Quick Triage, Deep Product Audit, Discovery/Market, MVP Cutline, Domain Logic, Flow/UX, Architecture/Security, AI/MCP, Growth, Release, Improve and Regression. It does not invent market demand or test results, and never changes live systems by default.

Portable agent skill (`SKILL.md` standard). Works in **Claude Code, Codex, Gemini CLI, Antigravity, Cursor, GitHub Copilot, Windsurf, ChatGPT Projects**, and any agent that can read a markdown instruction file.

## Install

### One command, all agents (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/arigunawanj/brutal-product-audit/main/install.sh | sh
```

Installs globally to:

| Agent | Path |
|---|---|
| Claude Code | `~/.claude/skills/brutal-product-audit/` |
| Codex (and other `.agents`-aware agents) | `~/.agents/skills/brutal-product-audit/` |
| Gemini CLI | `~/.gemini/skills/brutal-product-audit/` |
| Antigravity | `~/.gemini/antigravity/skills/brutal-product-audit/` |

Per-project instead (run inside your repo; writes `.claude/`, `.agents/`, `.gemini/`, `.agent/` skill folders):

```bash
curl -fsSL https://raw.githubusercontent.com/arigunawanj/brutal-product-audit/main/install.sh | sh -s -- --project
```

Or with the [skills CLI](https://skills.sh) (detects installed agents):

```bash
npx skills add arigunawanj/brutal-product-audit
```

### Per agent

- **Claude Code (plugin)**: `/plugin marketplace add arigunawanj/brutal-product-audit` then `/plugin install brutal-product-audit@brutal-product-audit`.
- **Gemini CLI (extension)**: `gemini extensions install https://github.com/arigunawanj/brutal-product-audit`.
- **Codex**: copy `skills/brutal-product-audit/` to `~/.agents/skills/` (or `.agents/skills/` in a repo). Optionally merge [`adapters/AGENTS.md`](adapters/AGENTS.md) into your `AGENTS.md`.
- **Antigravity**: copy `skills/brutal-product-audit/` to `~/.gemini/antigravity/skills/` (global) or `.agent/skills/` (workspace).
- **Cursor**: copy [`adapters/.cursor/rules/`](adapters/.cursor/rules) and `skills/` into your repo.
- **GitHub Copilot**: copy [`adapters/.github/`](adapters/.github) and `skills/` into your repo.
- **Windsurf**: copy [`adapters/.windsurf/rules/`](adapters/.windsurf/rules) and `skills/` into your repo.
- **ChatGPT Projects**: paste [`CHATGPT_PROJECT_INSTRUCTIONS.md`](CHATGPT_PROJECT_INSTRUCTIONS.md) into Project Instructions and attach `skills/brutal-product-audit/SKILL.md`, all files in `skills/brutal-product-audit/references/` and the report template.
- **Anything else**: paste or attach [the skill](skills/brutal-product-audit/SKILL.md) and relevant references as system / custom instructions.

Adapters in `adapters/` (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`) are project-level pointers to the skill — merge them into existing files, don't overwrite.

## Usage

Invoke by name (`/brutal-product-audit` where slash-skills are supported) or just ask naturally:

> Audit aplikasi ini dengan skill brutal-product-audit. Targetnya MVP untuk tim internal. Telusuri modul dan alur user yang ada, bantah keputusan lemah dengan bukti, tentukan apa yang dipangkas, perbaiki arah visual & mobile, lalu beri backlog P0–P3 dengan acceptance criteria. Jangan mengarang hasil testing.

A deep audit returns eight weighted dimensions, evidence coverage and justified findings; under 50% coverage no numeric overall, below 80% provisional, confirmed critical caps, and an independent stage-appropriate verdict: VALIDATE, SIMPLIFY, IMPROVE, HOLD, SHIP, PIVOT or KILL/DEFER. A high score never overrides a failed or unknown required release gate. Use the seven reference modules selectively. The scoring is a heuristic, not an industry certification. 

A report skeleton lives at [`skills/brutal-product-audit/templates/AUDIT_REPORT.md`](skills/brutal-product-audit/templates/AUDIT_REPORT.md).

## Notes

- Output language is Indonesian (casual, Gen Z tone). It roasts decisions, not people.
- The skill never claims tests or research it didn't do. Live research requires the agent to have web/browser tools of its own.
- Skill discovery paths vary by agent version; if auto-activation doesn't kick in, reference the skill explicitly.

## License

MIT
