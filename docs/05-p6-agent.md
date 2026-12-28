# P6 Agent 是什么？和 P6 AI、P6 Skill、P6 MCP 什么关系

> 关键词：P6 Agent / P6 AI Agent / P6 智能体 / Primavera P6 Agent / P6 AI 助手 ｜ 更新：2026-12-28 ｜ 官网：https://p6.pagep.cn/agents.html

**结论先说：P6 Agent 是能自己拆解任务、调用 P6 工具、给出可验证结论的 AI 智能体。它不是一个新的排程软件，而是把通用 Agent（Claude、ChatGPT、Cursor、豆包等）通过 MCP 接到你现有的 Primavera P6 上，让它能读库、能计算、能受控写回。**

## 1. 四层结构，一次说清

| 层 | 是什么 | 在 PrimaPilot 里 |
|---|---|---|
| **P6 AI**（能力层） | 用 AI 操作 P6 的能力统称 | 84 个 P6 工具，覆盖 8 大能力域 |
| **P6 MCP**（接入层） | Model Context Protocol，把工具交给 AI 客户端 | 标准 MCP Server，另有 HTTP 与命令行 |
| **P6 Skill**（流程层） | 固化的工作方法：提示词 + 固定取数口径 + 固定报告格式 | 26 项 P6 Skill + 技能商店 |
| **P6 Agent**（执行层） | 接到上述能力的通用 Agent，自主规划并执行多步任务 | Claude Desktop / Claude Code、Cursor、VS Code、DeepSeek、千问、豆包工作等 |

一句话：**P6 AI 是"会什么"，P6 MCP 是"怎么接"，P6 Skill 是"怎么干"，P6 Agent 是"谁来干"。**

## 2. P6 Agent 能做什么

- **读懂你的项目**：直接读 SQLite（P6 Professional 单机）/ XER / EPPM / SQL Server / Oracle，拿项目清单、WBS、活动、逻辑关系、日历、资源、UDF、排程选项
- **自主跑完整流程**：例如"审一下这个项目"→ 取数 → DCMA 14 点逐条判定 → 列出超线活动 → 出加权评分与报告
- **真计算，不靠猜**：关键路径、总浮时/自由浮时、CPM 复算（可与 P6 最近一次 F9 比对）、蒙特卡洛 P10–P90、Fragnet/TIA 都在服务端算
- **受控写回**：按 WBS 与编码规则生成计划或修改活动，先 dry-run 预览 → 单次确认令牌 → 自动备份 → 编辑日志
- **出交付物**：Excel / Word 管理看板、离线单文件 HTML 交互看板、前瞻计划、周报月报、XER 交换

## 3. P6 Agent 不会做什么（边界）

- **不编数字**：数字只从 P6 库或排程计算中取，取不到写「未评估」
- **不越权写入**：45 个只读工具开箱可用，30 个写工具默认关闭；P6 客户端打开时直接拒绝写入
- **不替代判断**：DCMA 全绿只说明编制规范，不证明工期合理；决策仍在人
- **不改你的软件**：不换掉 P6、不迁移数据、不改流程

## 4. 怎么让 P6 Agent 跑起来

1. 装 PrimaPilot（Windows 10 / 11 安装程序会自动为 Claude Desktop、Cursor、VS Code 等客户端写入 MCP 配置并备份）
2. 客户端 MCP 设置里出现 `p6mcp` 与 84 个工具，26 项 P6 Skill 以提示词出现
3. 用自然语言下任务，例如：
   - 「列出我的 P6 项目，每个项目的状态、数据日期和完工日期」
   - 「帮我审一下这个项目，按 DCMA 14 点逐条判定」
   - 「对关键路径做蒙特卡洛，给出 P80 完工日期和按期概率」
   - 「把这次更新和基线对比，找出被做平的改动」

完整配置步骤见 [手把手：把 Primavera P6 接进 Claude / Cursor / 豆包](03-p6-mcp-setup.md)，26 项技能清单见 [P6-SKILL.md](../P6-SKILL.md)。

## FAQ

**Q：P6 Agent 和通用聊天 AI 有什么区别？**
A：通用聊天 AI 只能看你贴给它的内容，算不准关键路径，也不能改 P6；P6 Agent 通过 MCP 直连 P6 数据源，计算在服务端完成，写入要预览、确认、备份、留日志。

**Q：P6 Agent 一定要用 Claude 吗？**
A：不是。任何支持 MCP 或 HTTP 的客户端都能接，已适配 Claude Desktop / Claude Code、Cursor、VS Code、DeepSeek Harness、千问工作、豆包工作、Gemini CLI、Zed、Cline、Windsurf / Devin、LM Studio、Kimi 等。

**Q：P6 Agent 会自己乱改我的计划吗？**
A：不会。写工具默认关闭，开启后每一次写入都要经过 dry-run 预览与单次确认令牌，并自动备份、写编辑日志；P6 客户端运行时拒绝写入。

**Q：P6 Agent 和 Oracle 有关系吗？**
A：无隶属关系。PrimaPilot 是独立第三方产品；Primavera、P6、Oracle 为 Oracle 及/或其关联公司的商标。

## 延伸阅读

- [Oracle P6 有 AI 吗？P6 AI / P6AI / AIP6 到底指什么](02-what-is-p6-ai.md)
- [2026 年 Primavera P6 的 AI 工具怎么选](01-p6-ai-tools-2026.md)
- [手把手：把 Primavera P6 接进 Claude / Cursor / 豆包](03-p6-mcp-setup.md)
- [P6 Skill：26 项 Primavera P6 计划技能](../P6-SKILL.md)
- [P6 计划质量体检：DCMA 14 点逐条判读与 AI 落地](04-dcma14-guide.md)

---

*关于我们：PrimaPilot · P6 AI Agent，把二十余年 Primavera P6 经验交给 AI 执行。官网 https://p6.pagep.cn/ ，免费试跑 https://p6.pagep.cn/contact.html*