# agentty-xyz/agentty

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/agentty-xyz/agentty) · [官网](https://agentty.xyz) · 个人维护

**终端里的智能体开发环境：统一编排多个 CLI 编码智能体**

用 Rust 与 Ratatui 构建的终端 ADE（Agentic Development Environment），将智能体会话、代码评审与迭代整合到一个终端工作流中。支持 Codex、Claude、Antigravity 三种官方 CLI 智能体，提供执行图（可检查/修改/批准的节点流程）、ag-harness 内置智能体循环、macOS Seatbelt/Linux Bubblewrap 沙箱、OTLP 会话追踪与 PostHog 遥测（可关闭），并有远程控制预览功能。当前 0.y.z 版本可能引入破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Codex/Claude/Antigravity 官方 CLI 智能体的统一编排
- 执行图提案机制：节点运行前可检查、修改、批准
- 内置 ag-harness 智能体循环，沙箱命令执行（Seatbelt/Bubblewrap）
- OTLP 会话追踪与手机/浏览器远程控制会话（预览）

## 适用场景

- 在终端中同时管理多个 AI 编码智能体会话
- 用执行图审阅并批准智能体的每步操作
- 通过手机或浏览器远程跟进仓库中的智能体任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: Agentty is an **ADE (Agentic Development Environment) for structured, controllable
> L14: AI-assisted software development**. Built with Rust and Ratatui,
> L95: Agentty currently supports Codex, Claude, and Antigravity. Install and authenticate at
> L171: - **Harness**: `/model` lists `ag-harness`, Agentty's built-in agent loop, with local

## 星数曲线

```mermaid
xychart-beta
    title "agentty-xyz/agentty 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05"]
    y-axis "stars" 39 --> 48
    line [41, 40, 41, 42, 44, 45, 46, 47, 47]
```

2026-11-02 41 → 2026-12-05 47（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7e98d6b20740` · [字段定义](../../DATASET.md)*
