# phinn/KinetAios

⭐ 18 · TypeScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/phinn/KinetAios) · [官网](https://phinn.github.io/KinetAios/) · 个人维护 · 中文 README

**本地优先的多引擎 AI agent 桌面仪表盘**

Electron 桌面应用，在一个窗口中并行运行七个 agent 引擎：五条自研 ReAct 线（V1–V5，含意图路由、DAG 并行工具调用、Plan-Execute-Verify、种群进化循环）加 Claude Code 与 Codex CLI。提供 30+ 内置工具（shell/文件/web/截图/鼠标键盘）、MCP 客户端与服务端、SQLite 长期记忆与记忆图谱、跨引擎 Pipeline 编排、会话分支与导出、插件系统（26 个内置插件）。仅支持 Windows 11 与 macOS，需用户自备 LLM API key，无账号与中继服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七引擎一窗口，按会话切换并通过 Pipeline 传递上下文
- 基于本地 SQLite 的长期记忆，跨引擎共享并在重启后保留
- MCP 客户端自动扫描本地配置 + 内置 MCP Server 远程调用本地 agent
- 30+ 内置工具与原生 Computer Use（截图/鼠标/键盘，无外部依赖）

## 适用场景

- 在同一界面并行管理多个项目的 agent 会话并统计 token 成本
- 让 Claude Code 与 Codex 共享同一份长期记忆
- 通过 MCP Server 让远程机器调用本地完整 agent
- 用 Pipeline 将多个引擎按阶段串联编排任务

## 场景标签

`Agent 框架` `Agent 记忆` `GUI 自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L22: A **local-first AI agent dashboard** for **Windows 11 and macOS — both first-class platforms** (the "Win" folder na
> L26: - 🔀 **Seven engines, one window** — Direct V1–V5 (in-house ReAct line) + Claude Code + Codex; switch per session, h
> L56: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "phinn/KinetAios 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-23", "2026-12-25"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-26 16 → 2026-12-25 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1ad73315ea7f` · [字段定义](../../DATASET.md)*
