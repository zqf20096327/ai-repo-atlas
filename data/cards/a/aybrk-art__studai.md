# aybrk-art/studai

⭐ 5 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/aybrk-art/studai) · 个人维护

**本地多 Agent 编排桌面工作台：统一调度多个编程 CLI**

基于 Rust + Tauri v2 的 Windows 桌面应用，将 OpenAI Codex、Google Antigravity、Claude Code 三个官方 CLI 汇聚到一个工作区，由主编排器并行分派子任务给自定义专家 Agent。提供 Git worktree 隔离与逐文件 diff 审批、人工审批门与执行回执（SQLite 本地存储）、密钥自动脱敏、MCP 集中管理与按 Agent 作用域分配、依赖感知的多步流水线。要求用户自备至少一个官方 CLI 订阅，不代理 API、不存储凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主编排器自动拆解任务并行分派（最多 4 并发 worker）
- Git worktree 隔离与 1-Click 逐文件 diff 审批/回滚
- 集中化 MCP Hub 与按 Agent 的 Write/MCP/Network 权限开关
- 实时 5 小时配额徽章与可选故障切换顺序

## 适用场景

- 在单窗口内同时使用已订阅的 Codex/Claude Code 等 CLI 而不产生额外 API 费用
- 让多个专家 Agent 并行协作开发并逐文件审查改动
- 集中管理多个编程 CLI 的 MCP 服务器配置

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Studai** is a free, open-source, local-first **multi-agent AI desktop workspace** built with **Rust** and **Tauri
> L18: > - **Studai is strictly a local orchestration layer** that lets you coordinate separate AI models together inside 

## 星数曲线

```mermaid
xychart-beta
    title "aybrk-art/studai 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `e924921ff7f5` · [字段定义](../../DATASET.md)*
