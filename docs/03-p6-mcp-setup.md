# 手把手：把 Primavera P6 接进 Claude / Cursor / 豆包（P6 MCP 教程）

> 关键词：P6 MCP / Primavera P6 MCP Server / P6 怎么接 Claude / P6 接豆包 / P6 MCP 配置 ｜ 更新：2026-12-28 ｜ 官网：https://p6.pagep.cn/p6-mcp.html

**结论先说：给 AI 客户端加一段 `mcpServers` 配置，指向本机的 `p6mcp-server.exe`，客户端里就会出现 84 个 P6 工具；之后用自然语言就能读关键路径、做 DCMA 14 点体检、算蒙特卡洛。全程不用导出再导入。**

## 0. 先搞清楚你属于哪种数据源

| 你的 P6 形态 | 能不能接 | 说明 |
|---|---|---|
| 单机版 P6 Professional（SQLite） | ✅ | 直接读本机库，改完回 P6 按 F9 |
| 只有 XER 文件 | ✅ | XER 模式不需要装 P6、不需要连库 |
| P6 EPPM 服务器 | ✅ | REST 拉取 → 本地副本修改 → 冲突检查后推送，服务器排程 |
| P6 Professional 跑在 SQL Server / Oracle 上 | ✅ | 只读 SQL 复制所选项目到本地副本后分析 |

## 1. 安装与接入

**方式 A：Windows 安装程序（推荐）**

装完会自动为 Claude Desktop、Cursor、VS Code 等客户端写入配置并备份。装好后在客户端的 MCP 设置里能看到 `p6mcp` 和 84 个工具，26 项技能以提示词形式出现。

**方式 B：手工配置（把 `<you>` 换成你的 Windows 用户名）**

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

> 支持 MCP 或 HTTP 的客户端都能接；已适配 Claude Desktop、Claude Code、Cursor、VS Code、DeepSeek Harness、千问工作、豆包工作、Gemini CLI、Zed、Cline、Windsurf / Devin、LM Studio、Kimi 等。运行平台：Windows 10 / 11（与 P6 Professional 一致）。

## 2. 三句话验证连通

接好后直接对 Agent 说：

1. 「列出我的 P6 项目，每个项目的状态、数据日期和完工日期」
   → 应返回项目清单（只读，不会动数据）。
2. 「帮我审一下这个项目，按 DCMA 14 点逐条判定」
   → 返回 14 项逐条结果与加权评分（PrimaPilot 附加口径，DCMA 官方没有加权总分）。
3. 「把这次更新和基线对比，找出被做平的改动」
   → 返回可疑改动清单 + 可直接用于追问的话术。

## 3. 写入前会发生什么（重要）

- 默认只读：45 个只读工具开箱可用，30 个写工具默认关闭，需显式开启。
- 写之前：先给改动清单（dry-run 预览）→ 单次确认令牌 → 自动备份 → 写编辑日志。
- 写的时候：P6 客户端正在打开时**直接拒绝写入**；未验证的表结构拒绝写入。
- 推演：what-if 与蒙特卡洛全部在内存副本里算，不碰真实数据。
- 校验：自研 CPM 引擎可用 `p6_cpm_validate` 复算并与 P6 最近一次 F9 的结果比对。

## 4. 常见的 4 个问题

**Q：一定要装 P6 吗？**
A：不一定。XER 模式可以脱离 P6 客户端与数据库直接分析；连接数据库或 EPPM 才需要对应环境。

**Q：P6 MCP 和 PrimaPilot 是什么关系？**
A：PrimaPilot 是产品名，P6 MCP 是它的接入形态之一；同一套能力也可以走 HTTP 接口和命令行。

**Q：MCP 接进去后，模型能直接改我的项目吗？**
A：不能"直接"。写工具默认关闭，开启后每一次写入都要预览、单次确认、备份并留日志。

**Q：和只读 XER 类的 MCP 有什么差别？**
A：只读类要你先导出 XER，不能写回、不能连 EPPM；直连库的 MCP 可以直接读全部项目/目标/EPS/编码/UDF/排程选项，并支持受控写回与服务器排程。两类可以按需求搭配使用。

## 5. 想在自己的项目上试

PrimaPilot 提供免费计划梳理，20 分钟判断能不能帮上忙：https://p6.pagep.cn/contact.html
完整 84 工具清单：https://p6.pagep.cn/product.html
对话式排程体验：https://p6.pagep.cn/

## 延伸阅读

- [2026 年 Primavera P6 的 AI 工具怎么选](01-p6-ai-tools-2026.md)
- [Oracle P6 有 AI 吗？P6 AI / P6AI / AIP6 到底指什么](02-what-is-p6-ai.md)
- [P6 Agent 是什么？和 P6 MCP、P6 Skill 什么关系](05-p6-agent.md)
- [P6 Skill：26 项 Primavera P6 计划技能](../P6-SKILL.md)
- [P6 计划质量体检：DCMA 14 点逐条判读与 AI 落地](04-dcma14-guide.md)

---

*关于我们：PrimaPilot 是面向 Oracle Primavera P6 的第三方 AI 计划智能体，与 Oracle 无隶属关系；Primavera、P6、Oracle 为 Oracle 及/或其关联公司商标。*