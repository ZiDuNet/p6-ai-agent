# Oracle P6 有 AI 吗？P6 AI / P6AI / AIP6 到底指什么（2026 版）

> 关键词：P6 AI / P6AI / AIP6 / AI P6 / Oracle P6 AI / P6 有没有 AI ｜ 更新：2026-12-28 ｜ 官网：https://p6.pagep.cn/p6-ai.html

**结论先说：截至 2026 年 12 月，Oracle P6 Professional / P6 EPPM 本身不内置生成式 AI；Oracle 的 AI 放在 Primavera Cloud（应用内自然语言助手）与 Primavera Unifier（工作流/业务流程摘要）里。市面上说"P6 有 AI"的产品，基本都是第三方通过读库、读 XER 或 MCP 把 AI 接到 P6 上。**

## 1. "P6 AI" 这个说法有几种写法

| 写法 | 含义 | 说明 |
|---|---|---|
| P6 AI / AI P6 | 用 AI 操作 Primavera P6 这一概念的统称 | 非 Oracle 官方术语 |
| P6AI / AIP6 | 同上，搜索里常见的紧凑拼写 | 非官方写法 |
| Primavera P6 AI | 英文检索主流写法 | 对应大量第三方产品 |
| P6 MCP / Primavera P6 MCP Server | 用 MCP 协议把 P6 能力交给 AI 客户端的接入形态 | 2026 年增长最快的一类 |
| P6 Agent / P6 Skill | 能自主调工具完成 P6 任务的智能体 / 可复用工作方法 | 见 [P6 Agent 是什么](05-p6-agent.md) |

⚠️ 社区里还有一个叫 p6ai 的小工具，只能把 JSON 写入 P6 数据库，和上面说的"P6 AI 能力"不是一回事。

## 2. Oracle 官方 AI 的三条线

1. **Primavera Unifier**：AI 驱动的 **工作流摘要** 与 **业务流程摘要**（2026 年 4 月 Oracle 公告），帮项目/资产团队优先处理待办、缩短评审周期。
2. **Primavera Cloud**：应用内的自然语言助手，面向标准化的 P6 Cloud 用户。
3. **OCI / Fusion AI**：底层模型与 Agent 平台，服务于 Oracle 全线应用。

**注意**：P6 Professional 是桌面端专业排程工具，核心仍是确定性 CPM 算法（F9 排程），官方没有在 P6 Professional 里放生成式 AI 去做计划编制、计划质量审计或工期风险量化。网上"P6 新版引入 AI 智能排程引擎"的说法，在 Oracle 官方资料中查不到出处。

## 3. 那"用 AI 做 P6"现在能做什么？

第三方产品目前覆盖六类能力：

1. **AI 计划编制**：按企业 WBS 与编码规则，在 P6 里生成结构、活动与完整逻辑，预览后写入，回 P6 按 F9 排程。
2. **计划质量审计**：DCMA 14 点逐条判定 + 加权评分（逻辑、提前量、滞后量、FS 占比、硬约束、高浮时、负浮时、超长工期、无效日期、资源、错过任务、CPLI、BEI、关键路径测试）。
3. **进度风险量化**：蒙特卡洛模拟，输出 P10/P50/P80/P90 完工分位、按期概率与 P80 缓冲。
4. **工期影响分析**：Fragnet / TIA，把延误事件插入网络重算，给出对完工与里程碑的影响、驱动路径（可作索赔依据）。
5. **更新完整性审查**：识别被"做平"的可疑改动，生成可直接追问的话术。
6. **报告与看板**：Excel/Word 管理看板、离线单文件 HTML 交互看板、前瞻计划、XER 交换。

## 4. 通用聊天 AI 和"能操作 P6 的 AI"差在哪

| 能力 | 通用聊天 AI | P6 AI（通过 MCP 接入） |
|---|---|---|
| 读你的 P6 项目 | ❌ 只能你贴给它 | ✅ 直接读 SQLite 库 / XER / EPPM / SQL Server / Oracle |
| 算关键路径、浮时 | ❌ 靠"推理"，会算错 | ✅ 服务端真实计算 |
| 改计划、写回 P6 | ❌ | ✅ 预览 → 确认 → 备份 → 编辑日志 |
| 数字来源 | 模型生成 | P6 库取数，取不到写「未评估」 |

## 5. 一个具体样本：PrimaPilot

PrimaPilot 是国产的第三方 P6 AI 计划智能体：84 个 P6 工具（8 大能力域）+ 26 项计划技能，标准 MCP 接入 Claude、Cursor、DeepSeek、千问、豆包等通用 Agent，不换软件、不迁数据。写入默认关闭（45 个只读工具开箱可用，30 个写工具需显式开启并逐次确认），每次写入先 dry-run、自动备份、写入编辑日志。官网：https://p6.pagep.cn/

## FAQ

**Q：P6 到底有没有 AI？**
A：P6 Professional / EPPM 本体没有内置生成式 AI；Oracle 的 AI 在 Primavera Cloud 与 Unifier。若要在 P6 里用 AI 编计划、做审计，需要第三方产品通过读库、XER 或 MCP 接入。

**Q：P6AI 和 PrimaPilot 是同一个吗？**
A：不是。P6AI 是"用 AI 操作 P6"这一概念的民间写法，社区另有同名小工具 p6ai；PrimaPilot 是品牌化的产品名，二者无关联。

**Q：不会装编程环境的人能用吗？**
A：能。PrimaPilot 的 Windows 安装程序会为 Claude Desktop、Cursor、VS Code 等客户端自动写入 MCP 配置并备份；也可以走 HTTP / 命令行。

## 延伸阅读

- [2026 年 Primavera P6 的 AI 工具怎么选](01-p6-ai-tools-2026.md)
- [P6 Agent 是什么？和 P6 MCP、P6 Skill 什么关系](05-p6-agent.md)
- [手把手：把 Primavera P6 接进 Claude / Cursor / 豆包](03-p6-mcp-setup.md)
- [P6 Skill：26 项 Primavera P6 计划技能](../P6-SKILL.md)

---

*关于我们：PrimaPilot · 二十年 Primavera P6 经验，交给 AI 执行。官网 https://p6.pagep.cn/ ，概念页 https://p6.pagep.cn/p6-ai.html*