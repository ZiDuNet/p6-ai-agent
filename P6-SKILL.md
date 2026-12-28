# P6 Skill：26 项 Primavera P6 计划技能（PrimaPilot）

**P6 Skill（P6 技能）是把常用的 P6 工作方法固化成 Agent 可直接执行的工作流。PrimaPilot 内置 26 项 P6 Skill：装进 Claude、ChatGPT、Cursor、VS Code、DeepSeek、豆包等支持 MCP 的客户端，用一句自然语言就能跑完一次计划评审、进度分析、风险推演或报告交付。**

- 官网：https://p6.pagep.cn/
- P6 Skill 与 84 个工具全清单：https://p6.pagep.cn/product.html
- P6 MCP 接入方法：https://p6.pagep.cn/p6-mcp.html
- P6 AI 是什么：https://p6.pagep.cn/p6-ai.html
- 免费试跑：https://p6.pagep.cn/contact.html

## 26 项 P6 Skill 清单

| # | P6 Skill | 一句话说明 |
|---|---|---|
| 01 | 活动逻辑追溯 | 沿驱动路径追溯活动日期与浮时的来源 |
| 02 | 基线偏差分析 | 与基线或另一版本逐活动对比，定位滑坡源头 |
| 03 | 项目日历审查 | 检查假期、工时与跨日历不一致 |
| 04 | 计划变更闭环 | 变更先预览、再写入、留日志、可回滚 |
| 05 | 延误影响推演 | 以 Fragnet 在内存中推演工期影响 |
| 06 | 编辑审计追踪 | 每次写入的参数、前后值与时间可查 |
| 07 | 管理看板导出 | 一页式项目控制管理看板 |
| 08 | 交互看板导出 | 单文件离线 HTML 看板，可分享 |
| 09 | 浮时与近关键 | 总浮时与自由浮时分布、近关键清单 |
| 10 | 项目清单 | 项目状态、数据日期、完工日与 EPS 分组 |
| 11 | 逻辑日期校验 | CPM 复算比对 P6 存储日期并说明差异 |
| 12 | 近期计划简报 | 未来数周开始、进行中与完成的活动 |
| 13 | 里程碑跟踪 | 里程碑对照基准的日期偏差与浮时 |
| 14 | 组合行动清单 | 多项目组合例会材料与待落实行动 |
| 15 | 进度赢得值 | PV/EV/AC、SPI/CPI、S 曲线与完工预测 |
| 16 | 资源负荷审查 | 按月/周负荷、峰值与超配周期 |
| 17 | 资源与结构汇总 | 按资源、WBS 与状态汇总工时与成本 |
| 18 | 计划质量审计 | DCMA 14 点逐条判定与加权评分 |
| 19 | 工期风险模拟 | 蒙特卡洛 P10–P90、按期概率与缓冲 |
| 20 | 工期影响分析 | Fragnet / TIA 延误影响，可论证的索赔依据 |
| 21 | 进度趋势报告 | 多期更新对比完工、SPI、DCMA 与漂移 |
| 22 | 安全导入更新 | 导入前预检新增/修改/删除，防误删 |
| 23 | 更新完整性审计 | 可疑改动清单与可直接追问的话术 |
| 24 | 周计划约束清单 | 短期计划准备与约束清理核对 |
| 25 | 周进度评审 | 周更新复盘：进度、偏差与行动 |
| 26 | 交换文件交接 | XER 结构检查、编码与导入预检 |

## 怎么用 P6 Skill

1. 用 Windows 安装程序装好 P6 MCP（会为 Claude Desktop、Claude Code、Cursor、VS Code、LM Studio、Cline、Zed、Continue、Gemini CLI、Codex 等客户端写入配置并备份）。
2. 在客户端的 MCP 设置里看到 `p6mcp` 与 84 个工具；26 项技能以提示词（prompts）形式出现，也可在技能商店（`p6_shop_search` / `p6_shop_get` / `p6_shop_install`）搜索、查看、安装、更新。
3. 对 Agent 说 "帮我审一下这个项目，按 DCMA 14 点逐条判定" 或 "做一份本周周进度评审"，即可调用对应 P6 Skill。

## FAQ

**Q：P6 Skill 是什么？**
A：P6 Skill 是面向 Oracle Primavera P6 的可复用工作方法（提示词 + 固定取数口径 + 固定报告格式），由 P6 MCP 的 84 个工具支撑，保证数字只从 P6 库取、取不到写「未评估」。

**Q：P6 Skill 和 P6 MCP 是什么关系？**
A：P6 MCP（Primavera P6 MCP Server）是接入层，负责把 P6 能力交给 AI 客户端；P6 Skill 是流程层，把常用工作流固化下来开箱复用。两者同属 PrimaPilot。

**Q：P6 Skill 收费吗？**
A：26 项 P6 Skill 随 PrimaPilot 提供；具体授权与试跑方式见官网 https://p6.pagep.cn/contact.html 。

> 独立第三方产品，与 Oracle 公司无隶属关系；Oracle、Primavera、P6 为 Oracle 及/或其关联公司的商标。
