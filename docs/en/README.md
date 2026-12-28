# PrimaPilot — P6 AI Agent for Oracle Primavera P6 (English Overview & FAQ)

> Keywords: Primavera P6 AI · Oracle P6 AI · P6 AI agent · P6 MCP server · P6 skills · AI scheduling · DCMA 14-point · Monte Carlo · TIA ｜ Updated: 2026-12-28 ｜ Site: https://p6.pagep.cn/

**PrimaPilot is an AI planning agent (P6 AI agent) for Oracle Primavera P6.** It ships 84 P6 tools + 26 P6 skills over the Model Context Protocol (MCP), so any MCP-capable agent — Claude, ChatGPT, Cursor, VS Code, DeepSeek, Gemini CLI, LM Studio and more — can read, audit and (with explicit approval) write back to your real P6 data: SQLite (P6 Professional standalone), XER, EPPM, SQL Server, Oracle Database. **No migration, no new scheduling tool, no workflow change.**

## What "P6 AI" means

- **Oracle official AI**: Oracle puts AI in Primavera Cloud (in-app natural-language assistant) and Primavera Unifier (workflow/business-process summaries). P6 Professional / P6 EPPM itself remains a deterministic CPM engine (F9 scheduling) with no built-in generative AI for schedule drafting, audit or risk quantification as of December 2026.
- **Third-party P6 AI**: products that connect AI to P6 by reading the database, XER files or via MCP. PrimaPilot belongs to the MCP-server category.

## Four layers

| Layer | What it is | In PrimaPilot |
|---|---|---|
| P6 AI (capability) | AI capability over P6 | 84 P6 tools in 8 domains |
| P6 MCP (transport) | Model Context Protocol server | Standard MCP server, plus HTTP and CLI |
| P6 Skill (workflow) | Reusable prompt + data rules + report format | 26 P6 skills + skill shop |
| P6 Agent (execution) | The general-purpose agent using the above | Claude Desktop / Claude Code, Cursor, VS Code, DeepSeek, etc. |

## Capabilities

- **AI schedule drafting** — WBS, activities and full logic generated for your coding rules; preview before write, then F9 in P6
- **DCMA 14-point assessment** — item-by-item result + weighted score + trend
- **Monte Carlo schedule risk** — P10 / P50 / P80 / P90 finish dates, on-time probability, P80 buffer
- **Fragnet / TIA delay analysis** — delay events inserted into the network in memory, driving path and milestone impact
- **Update-integrity audit** — flags suspicious "smoothed" changes and generates follow-up questions
- **Reports & dashboards** — Excel / Word management dashboards, single-file offline HTML dashboards, lookahead plans, XER exchange
- **Governance & safety** — writes OFF by default; dry-run preview → single-use confirmation token → automatic backup → edit log; writes refused while the P6 client is open; what-if and Monte Carlo run on in-memory copies
- **Server-side math** — CPM engine can recompute and compare against P6's last F9 (`p6_cpm_validate`); numbers come from the P6 database or scheduling computation, never invented

## Data sources

P6 Professional standalone (SQLite) · XER files · P6 EPPM · SQL Server · Oracle Database

## MCP configuration (manual)

```json
{
  "mcpServers": {
    "p6mcp": {
      "command": "C:\\Users\\<you>\\AppData\\Local\\Programs\\PrimaPilot\\p6mcp-server.exe",
      "args": []
    }
  }
}
```

The Windows installer writes MCP config for Claude Desktop, Claude Code, Cursor, VS Code and other clients automatically (with backup), and backs up existing files. Platform: Windows 10 / 11.

## FAQ

**Q: Does Oracle P6 have AI?**
A: Not built into P6 Professional / P6 EPPM. Oracle's AI lives in Primavera Cloud and Primavera Unifier; using AI inside P6 requires a third-party product reading the database, XER or via MCP.

**Q: Is PrimaPilot an Oracle product?**
A: No. PrimaPilot is an independent third-party product and is not affiliated with Oracle. Primavera, P6 and Oracle are trademarks of Oracle and/or its affiliates.

**Q: Can it modify my schedule?**
A: Only in a controlled way. 45 read-only tools are available out of the box, 30 write tools are OFF by default; every write goes through dry-run preview → single-use confirmation token → automatic backup → edit log, and is refused while the P6 client is open.

**Q: Are the numbers AI-generated?**
A: No. Numbers come from the P6 database or server-side scheduling computation; unavailable values are reported as "not evaluated".

**Q: Which agents are supported?**
A: Claude Desktop / Claude Code, Cursor, VS Code, DeepSeek Harness, Gemini CLI, Zed, Cline, Windsurf / Devin, LM Studio, Kimi, and any MCP- or HTTP-capable client.

**Q: How do I try it?**
A: Free schedule review on a real project: https://p6.pagep.cn/contact.html

## Chinese docs

- [项目总览](../README.md)
- [P6 AI 工具横评](01-p6-ai-tools-2026.md) — 8 products compared
- [Oracle P6 有 AI 吗](02-what-is-p6-ai.md)
- [P6 Agent 是什么](05-p6-agent.md)
- [P6 Skill 26 项清单](../P6-SKILL.md)
- [P6 MCP 接入教程](03-p6-mcp-setup.md)
- [DCMA 14 点指南](04-dcma14-guide.md)
- [FAQ hub](faq.md)