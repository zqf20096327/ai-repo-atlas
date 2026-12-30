# PyModel/antigravity-mcp

⭐ 176 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/PyModel/antigravity-mcp) · [官网](https://github.com/PyModel/antigravity-mcp#install) · 组织维护

**把 Pi/OpenCode/Codex/Claude Code 编码代理接入 Antigravity 模型的 MCP 桥**

一个本地 MCP stdio 服务器，将支持 MCP 的编码代理（Pi、OpenCode、Codex、Claude Code 等）委托任务路由到经认证的 Antigravity CLI（agy）背后的 Gemini 等模型。提供模型 ID 解析、会话保持、用量报告与结果大小上限，支持 set_model 固定模型与 follow_up 续接会话。要求 macOS/Linux（Windows 为实验性）、Node.js 20+ 与已安装的 agy CLI。README 声明这是独立维护的集成，非官方产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 agy CLI 将编码代理任务委托给 Gemini 4 等模型，支持模型路由与会话续接
- 提供 analyze_files、deep_search、delegate、follow_up、set_model 等 MCP 工具
- Claude Code 原生插件一键安装并带 /agy 实时监视面板
- 从账户实时模型清单解析 ID，报告用量与不完整结果诊断

## 适用场景

- 让 Claude Code/Codex 等代理在保持自身工作流的同时把研究、代码评审任务委托给 Gemini
- 在订阅计划内切换不同 Gemini 4 模型与 effort 等级执行实现任务
- 多轮委托：大源材料留在委托会话中，宿主只取回结论

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Connect your coding agent to Antigravity models for research, code review, and implementation.** Use Pi, OpenCode
> L116: 2. Antigravity MCP resolves the selected model against `agy models` and runs the task in an AGY conversation.
> L145: - macOS or Linux, with a coding-agent host that supports local MCP stdio (serves **MCP `2026-07-28`** with `server

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/antigravity-mcp 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 191
    line [17, 33, 38, 39, 42, 44, 43, 46, 147, 151, 150, 154, 155, 156, 157, 169, 168, 169, 170, 171, 172, 173, 176]
```

2026-12-01 17 → 2026-12-30 176（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `96585165a4c6` · [字段定义](../../DATASET.md)*
