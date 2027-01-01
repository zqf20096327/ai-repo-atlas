# melih-unsal/nightskill

⭐ 89 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://nightskill.web.app/) · 个人维护

**把网页/桌面应用操作录成 MCP 工具，重跑无需模型**

一个命令行工具及其桌面应用：先由 Claude Code 等 agent 在沙箱里完成一次操作，nightskill 从会话中读取步骤，生成带类型参数的 MCP server、Agent Skills 与测试报告，工具需在应用新副本上连续两次测试通过才算验证。之后以一条命令或一句话重放任务，重放路径不调用模型，可对 CSV/Excel 整表逐行执行，支持任务以链接分享、应用变更后 heal 修复。支持 Windows/Mac/Linux，英语与土耳其语，数据留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 agent 会话自动生成 MCP server 与 Agent Skills，工具带测试报告
- 重放执行不经模型，整表逐行运行成本为零，断点后不重复录入
- 无 API 的网页与桌面应用也可被探索并生成工具
- 应用变更后 nightskill heal 只重新学习失效工具

## 适用场景

- 重复录入 CRM 的业务流程录一次后批量执行
- 让 Claude Code 用一次工具调用替代逐页点击
- 把学到的任务做成链接分享给他人免配置运行
- 对 Excel/CSV 中的每行数据批量执行应用操作

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L40: **Your AI does the job once. After that, it's one command, no model, $0.** This is the command line tool that the a
> L90: nightskill explores a web or desktop app, even one with no API, and writes an MCP server for it: tools such as "add
> L91: customer" or "export the image", each tested on the real app. Claude Code, Codex, Gemini CLI, OpenClaw or any

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 31 --> 94
    line [36, 43, 49, 56, 62, 71, 79, 85, 86, 87, 88, 89]
```

2026-12-18 36 → 2027-01-01 89（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `92812f7449ea` · [字段定义](../../DATASET.md)*
