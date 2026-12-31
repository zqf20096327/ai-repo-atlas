# melih-unsal/nightskill

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://nightskill.web.app/) · 个人维护

**把网页与桌面应用学成已测试的 MCP 工具，之后无模型运行**

一个 Python CLI（另有桌面应用）：记录 AI 助手（如 Claude Code 经 Playwright MCP）在网页或桌面应用中完成一次任务的步骤，自动将其转为带类型参数的 MCP 服务器工具与 Agent Skills，工具须在同一应用的新副本上测试通过两次才计入验证；之后可脱离模型以命令复跑，支持按 CSV/Excel 表格逐行执行、任务链接分享与 `nightskill heal` 修复应用变更后失效的工具。数据留在本地，需 Python 3.12+，不需 Docker；学习阶段需选择模型并可能需 API key。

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

- 从 AI 会话自动生成 MCP 服务器与 Agent Skills，含测试报告
- 生成的工具内不含模型，复跑与批量表格执行零模型开销
- 支持 claude/codex/cursor/gemini/copilot/openclaw 等 --connect 目标
- 安全机制：学习时不触发发送/购买/删除类控件，任务链接不含登录凭据

## 适用场景

- 把在无 API 的 CRM/后台中重复的录入任务变成命令逐行批跑
- 为 Claude Code 等 MCP 客户端生成对某应用的一组已测试工具
- 把学到的任务做成链接分享给他人，对方无需 API key 即可运行

## 场景标签

`浏览器自动化` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L36: **Your AI does the job once. After that, it's one command, no model, $0.** This is the command line tool that the a
> L86: nightskill explores a web or desktop app, even one with no API, and writes an MCP server for it: tools such as "add
> L87: customer" or "export the image", each tested on the real app. Claude Code, Codex, Gemini CLI, OpenClaw or any

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 31 --> 93
    line [36, 43, 49, 56, 62, 71, 79, 85, 86, 87, 88]
```

2026-12-18 36 → 2026-12-31 88（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1d80c0a36832` · [字段定义](../../DATASET.md)*
