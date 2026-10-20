# Brutal Product Audit

Evidence-first, brutally candid product / UX / MVP audit — in Indonesian Gen Z voice. Bongkar modul, user flow, UI/UX, responsive, accessibility, lalu kasih backlog P0–P3 yang bisa langsung dikerjain.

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
- **ChatGPT Projects**: paste [`CHATGPT_PROJECT_INSTRUCTIONS.md`](CHATGPT_PROJECT_INSTRUCTIONS.md) into Project Instructions and attach `skills/brutal-product-audit/SKILL.md`.
- **Anything else**: paste or attach [`skills/brutal-product-audit/SKILL.md`](skills/brutal-product-audit/SKILL.md) as system / custom instructions.

Adapters in `adapters/` (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`) are project-level pointers to the skill — merge them into existing files, don't overwrite.

## Usage

Invoke by name (`/brutal-product-audit` where slash-skills are supported) or just ask naturally:

> Audit aplikasi ini dengan skill brutal-product-audit. Targetnya MVP untuk tim internal. Telusuri modul dan alur user yang ada, bantah keputusan lemah dengan bukti, tentukan apa yang dipangkas, perbaiki arah visual & mobile, lalu beri backlog P0–P3 dengan acceptance criteria. Jangan mengarang hasil testing.

Every audit includes an **honest scorecard**: 7 weighted dimensions (0–10) rolled into an overall /100, with uninspected areas marked N/A, hard caps when P0/P1 issues are open, and the math shown — no grade inflation.

A report skeleton lives at [`skills/brutal-product-audit/templates/AUDIT_REPORT.md`](skills/brutal-product-audit/templates/AUDIT_REPORT.md).

## Notes

- Output language is Indonesian (casual, Gen Z tone). It roasts decisions, not people.
- The skill never claims tests or research it didn't do. Live research requires the agent to have web/browser tools of its own.
- Skill discovery paths vary by agent version; if auto-activation doesn't kick in, reference the skill explicitly.

## License

MIT
