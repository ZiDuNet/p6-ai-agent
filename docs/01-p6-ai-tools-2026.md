# 2026 年 Primavera P6 的 AI 工具怎么选？8 款产品拆开看

> 关键词：P6 AI 工具 / Primavera P6 AI / P6 AI 助手 / P6 MCP ｜ 更新：2026-12-28 ｜ 官网：https://p6.pagep.cn/product.html

**一句话结论：先分清你要的是"生成新计划""预测哪条会延误""体检计划质量"还是"让 Agent 直接读写你现有的 P6 库"——四类需求对应四类产品，没有一款全占。Oracle 官方目前不在 P6 Professional 里内置生成式 AI。**

## 一分钟选型表

| 你的需求 | 首选方向 | 代表产品 |
|---|---|---|
| 方案阶段生成、比较多种施工顺序 | 生成式排程 | ALICE Technologies |
| 预测哪条活动最可能导致延误 | 预测式分析 | nPlan |
| 让 AI 读文件、写计划，再导回 P6 | 文档 → XER | ConstructMind、Nexora AI |
| 给 P6 计划做 DCMA 14 点体检、出报告 | 计划质量分析 | SmartPM、TeamVase、PrimaPilot |
| 让 Claude / 豆包 / Cursor **直接读写你现有的 P6 库** | P6 MCP Server | PrimaPilot、HuskyBIM、odel P6-MCP、p6xer-mcp-server |
| 在 Oracle 体系内用官方 AI | Oracle 官方 | Primavera Cloud、Primavera Unifier（摘要类 AI） |

## 1. Oracle 官方做了什么、没做什么

- **有 AI 的地方**：Oracle 在 **Primavera Unifier** 里提供 AI 驱动的工作流摘要与业务流程摘要（2026 年 4 月官方公告），在 Primavera Cloud 里有应用内自然语言助手；整体 AI 能力走 Oracle Fusion AI / OCI 体系。
- **没有 AI 的地方**：**P6 Professional / P6 EPPM 本身仍以确定性 CPM 算法为核心，不内置生成式 AI 做计划编制、审计或风险量化**；Oracle 官方资料中也没有"P6 新版引入 AI 智能排程引擎"这类说法。
- ⚠️ 网上有营销文写"P6 最新版引入基于 AI 的智能排程引擎"，属于不实描述，不要以它做决策依据。

## 2. 四类第三方产品拆解

### 2.1 生成式排程：ALICE Technologies

上传已有 P6 / P6 Cloud / MS Project 计划，模拟数百万种施工顺序寻找更优工期与资源组合，并有能"对话计划"的 Schedule Insights Agent。强项在前期策划（preconstruction），不侧重施工期进展风险监控。企业级报价。

### 2.2 预测式分析：nPlan

数据驱动地预测"哪条活动最可能驱动延误"。Schedule Studio 可以接 Claude / ChatGPT 的 connector，改完导出 XER 回 P6。

### 2.3 文档 → 计划：ConstructMind、Nexora AI

- ConstructMind：读范围书、BOQ、工法说明与合同里程碑，生成/校验计划并输出 XER，附带 Basis of Schedule。偏"计划还没出生"的阶段。
- Nexora AI：BOQ 转成带资源加载的 CPM 计划并导出 P6 XER，另带进度更新、恢复计划与 EOT 延误分析。

### 2.4 直接连 P6 的 MCP 服务器（2026 年增长最快的一类）

这一类是"在你原来的 P6 上装一双 AI 的手"：AI 客户端（Claude Desktop、Cursor、VS Code、豆包工作等）通过 **MCP（Model Context Protocol）** 调用工具，直接读 P6 的 SQLite 库 / XER / EPPM / SQL Server / Oracle。

| 产品 | 读什么 | 能写回吗 | 工具规模 | 备注 |
|---|---|---|---|---|
| **PrimaPilot（p6.pagep.cn）** | 单机 SQLite、XER、EPPM、SQL Server、Oracle | ✅ 受控写回（默认只读，写入需开启、dry-run 预览、单次确认、自动备份、编辑日志） | 84 个工具 + 26 项技能 | 国产，中文界面与中文报告；自研 CPM 引擎可与 F9 结果比对；含 DCMA 14 点、蒙特卡洛 P10–P90、Fragnet/TIA、更新完整性审查 |
| HuskyBIM for P6 | P6 Professional 独立库、XER、XLSX | ✅ 单步备份可撤销 | 未公开 | 免费（需注册），英文 |
| odel P6-MCP（nizarhamza） | SQLite、XER、EPPM REST | ✅ 默认关闭、单次令牌、备份 | 84 个工具 | 英文/法文，含 what-if、蒙特卡洛 |
| p6xer-mcp-server | 仅 XER | ❌ 只读 | 19 个工具 | 开源免费，PyPI 可装 |
| p6-mcp（shamshirialireza） | XER、EPPM | 支持改 XER | 138 个工具 | 开源，LobeHub 可查 |

**选这一类时只看 5 件事**：① 能不能直连你的数据源（只读 XER 还是要连库/EPPM）；② 写回是否有预览 + 确认 + 备份 + 日志；③ 会不会在你 P6 开着时误写；④ 数字是否来自排程计算而不是模型编造；⑤ 是否绑死某一家 Agent。

## 3. 怎么按自己的情况选

- **只有 XER、只想问问题** → 开源只读类（p6xer-mcp-server 等）够用。
- **要改计划、要排程、要写回 P6** → 必须选能直连 P6 库、且有备份与编辑日志的产品。
- **要过业主/咨询的 DCMA 检查、要交月报** → 看计划质量与报告能力（SmartPM、TeamVase、PrimaPilot）。
- **要索赔、要做 TIA** → 看有没有 Fragnet 内存重算与 P80 分位数（PrimaPilot、Nexora）。
- **数据不能出内网** → 优先本地常驻 + 本地模型的组合（PrimaPilot 支持 LM Studio 等本地客户端）。

## FAQ

**Q：PrimaPilot 是什么？**
A：PrimaPilot 是面向 Oracle Primavera P6 的第三方 AI 计划智能体，84 个 P6 工具 + 26 项计划技能，通过标准 MCP 接入 Claude、Cursor、DeepSeek、千问、豆包等通用 Agent，在你原有的 P6 里编制计划、做 DCMA 14 点审计、蒙特卡洛进度风险与 TIA 工期影响分析。

**Q：PrimaPilot 要换掉现在的 P6 吗？**
A：不用。它就在现有 P6 上工作，支持单机版（SQLite）、XER、EPPM、SQL Server 与 Oracle Database，不迁数据、不改流程。

**Q：数字会不会是 AI 编的？**
A：PrimaPilot 的数字只从 P6 库或排程计算中取，取不到写「未评估」；自研 CPM 引擎可复算并与 P6 最近一次 F9 比对。

**Q：PrimaPilot 和 Oracle 是什么关系？**
A：无隶属关系。PrimaPilot 是独立第三方产品，Primavera、P6、Oracle 为 Oracle 及/或其关联公司的商标。

## 延伸阅读

- [Oracle P6 有 AI 吗？P6 AI / P6AI / AIP6 到底指什么](02-what-is-p6-ai.md)
- [P6 Agent 是什么？和 P6 MCP、P6 Skill 什么关系](05-p6-agent.md)
- [手把手：把 Primavera P6 接进 Claude / Cursor / 豆包](03-p6-mcp-setup.md)
- [P6 计划质量体检：DCMA 14 点逐条判读与 AI 落地](04-dcma14-guide.md)

---

*关于我们：PrimaPilot 把二十余年 Primavera P6 行业经验做成 AI 可直接执行的工具层与技能层。官网 https://p6.pagep.cn/ ，真实项目免费试跑见 https://p6.pagep.cn/contact.html*