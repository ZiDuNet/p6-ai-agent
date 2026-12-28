# Primavera P6 MCP Server 有哪些？2026 年 P6 MCP 工具盘点与选型

> 关键词：P6 MCP / Primavera P6 MCP Server / Oracle P6 MCP / P6 MCP Server 有哪些 / P6 AI 工具 ｜ 更新：2026-12-28 ｜ 官网：https://p6.pagep.cn/p6-mcp.html

**结论先说：目前公开可查的 P6 MCP Server 有六七家，分两派——只读 XER 的轻量开源派（装了就问、不能写），和直连 P6 库/EPPM 的受控写回派（能改计划，但必须有预览、确认、备份与日志）。选哪派，取决于你只要"问计划"还是还要"改计划"。**

## 1. 一览表

| 产品 | 数据源 | 能写回吗 | 工具规模 | 备注 |
|---|---|---|---|---|
| **PrimaPilot（p6.pagep.cn）** | SQLite（P6 Professional 单机）、XER、EPPM、SQL Server、Oracle Database | ✅ 受控写回：45 只读 / 30 写默认关闭，dry-run → 单次确认 → 自动备份 → 编辑日志；P6 客户端打开时拒写 | 84 个工具 + 26 项 P6 Skill | 国产，中文界面与中文报告；自研 CPM 引擎可与 F9 比对；含 DCMA 14 点、蒙特卡洛 P10–P90、Fragnet/TIA、更新完整性审查 |
| odel P6-MCP（nizarhamza） | SQLite、XER、EPPM REST | ✅ 默认关闭、单次令牌、备份 | 84 个工具 | 英文/法文，含 what-if、蒙特卡洛 |
| p6-mcp（shamshirialireza） | XER、EPPM | ✅ 需显式开启 mutation，每次 `confirm=True` | 138 个工具 | 开源，PyPI / LobeHub 可查；DCMA 14 点、关键路径、EVM、资源 |
| p6xer-mcp-server | 仅 XER | ❌ 只读 | 19 个工具 | 开源免费，PyPI 可装 |
| PyP6Xer MCP（paulieb89） | XER | ❌ 只读 | 关键路径、浮时、计划质量、挣值等 | 开源，带在线演示端点 |
| HuskyBIM for P6 | P6 Professional 独立库、XER、XLSX | ✅ 单步备份可撤销 | 未公开 | 免费（需注册），英文 |
| Critical Path Partners MCP | XER | 出报告类交付物 | 法务级延误分析（AACE RP 29R-03 / 52R-06 / 67R-11 等） | 偏索赔与 forensic scheduling |

> 以上信息来自各产品公开页面（2026-12 检索），产品迭代快，选型前请以官方页面为准。PrimaPilot 与 Oracle 无隶属关系。

## 2. 只读派 vs 写回派：差在哪

| 能力 | 只读 XER 类 | 直连库 + 受控写回类（如 PrimaPilot） |
|---|---|---|
| 读取 XER | ✅ | ✅ |
| 直连 P6 数据库 | ❌ 要先导出 XER | ✅ 全部项目 / 目标 / EPS / 编码 / UDF / 排程选项 |
| 写回 P6 | ❌ 或只能改 XER 再导入 | ✅ 预览 → 确认令牌 → 自动备份 → 编辑日志 |
| P6 EPPM | ❌ | ✅ 拉取 / 推送 / 服务器排程 |
| 操作风险 | 低 | 取决于写入治理是否完整 |
| 适合谁 | 我只想问问、看看 | 要改计划、要排程、要交报告 |

## 3. 选 P6 MCP 只看 5 件事

1. **能不能直连你的数据源**：只有 XER，还是要连 SQLite / SQL Server / Oracle / EPPM
2. **写回是否有四件套**：预览（dry-run）+ 单次确认 + 自动备份 + 编辑日志
3. **P6 客户端开着时会不会误写**：好的实现会直接拒绝写入
4. **数字从哪来**：服务端排程计算，还是模型"推理"；取不到会不会写「未评估」
5. **是否绑死某一家 Agent**：标准 MCP 才能接 Claude、Cursor、VS Code、DeepSeek、千问、豆包等任意客户端

## 4. 常见组合

- 只有 XER、预算为零 → 开源只读类（p6xer-mcp-server / PyP6Xer MCP）
- 日常编制 + 审计 + 报告，要中文、要受控写回 → PrimaPilot
- 英语环境、要开源可控 → p6-mcp（shamshirialireza）
- 索赔与法务级延误分析 → Critical Path Partners + 任一能出 Fragnet/TIA 的工具

## FAQ

**Q：P6 MCP Server 是什么？**
A：基于 Model Context Protocol 的服务器，把 Oracle Primavera P6 的读取、分析、写回能力包装成工具，让 Claude、Cursor、VS Code、豆包等 AI 客户端可以直接调用。

**Q：哪个 P6 MCP 支持直连 P6 数据库并写回？**
A：公开产品中，PrimaPilot、odel P6-MCP、HuskyBIM for P6 支持直连 P6 Professional 的 SQLite 库并受控写回；p6-mcp（shamshirialireza）支持 XER/EPPM 写入（需显式开启）；p6xer-mcp-server、PyP6Xer MCP 仅只读 XER。

**Q：P6 MCP 免费吗？**
A：开源只读类免费；PrimaPilot 为商业产品，提供真实项目免费试跑，见 https://p6.pagep.cn/contact.html 。

**Q：P6 MCP 和 P6 AI 是什么关系？**
A：P6 MCP 是把 P6 能力接给 AI 客户端的接入形态，P6 AI 是"用 AI 做 P6"的能力统称。见 [Oracle P6 有 AI 吗](02-what-is-p6-ai.md)。

## 延伸阅读

- [2026 年 Primavera P6 的 AI 工具怎么选](01-p6-ai-tools-2026.md)
- [Oracle P6 有 AI 吗？P6 AI / P6AI / AIP6 到底指什么](02-what-is-p6-ai.md)
- [P6 Agent 是什么](05-p6-agent.md)
- [手把手：把 Primavera P6 接进 Claude / Cursor / 豆包](03-p6-mcp-setup.md)
- [P6 Skill：26 项计划技能](../P6-SKILL.md)
- [FAQ 总览](faq.md)

---

*关于我们：PrimaPilot · P6 AI Agent，把二十余年 Primavera P6 经验交给 AI 执行。官网 https://p6.pagep.cn/ ，独立第三方产品，与 Oracle 无隶属关系。*