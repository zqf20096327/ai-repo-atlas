# arcuru/chaz

⭐ 69 · Rust · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/arcuru/chaz) · [官网](https://chaz.is) · 个人维护

**基于 Eidetica 的实验性 AI Agent 编排器**

Chaz 是构建在 Eidetica 之上的实验性 AI agent 编排器，可从本地终端、脚本或 Matrix/Discord 会话运行同一个 agent；agent 能使用工具、执行定时任务并参与持久化、可共享的会话。本地 YAML 配置指定 Eidetica 连接、执行角色与模型后端，agent 配置存于 Agent DB；启动时不会自动创建 Eidetica store 或登录。README 声明处于实验阶段，API、配置与磁盘状态可能变更。开发流程基于 nix 与 just。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 同一 agent 支持终端、脚本与 Matrix/Discord 聊天入口
- 支持工具调用、定时任务与持久化可共享会话
- 本地 YAML 统一配置 Eidetica 连接、执行角色与模型后端
- 提供 TUI 会话中心与单条 prompt 命令行模式

## 适用场景

- 在终端 TUI 中管理多个 agent 会话
- 将 agent 接入 Matrix 或 Discord 群聊
- 让 agent 运行定时任务并调用工具

## 场景标签

`聊天机器人` `Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Chaz is an experimental AI agent orchestrator built on Eidetica. Run an agent from a local terminal, a script, or a 
> L9: Follow Getting Started to install Chaz, provision a local Eidetica login, and create your first Living Agent. Chaz d

## 星数曲线

```mermaid
xychart-beta
    title "arcuru/chaz 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-09", "2026-12-12"]
    y-axis "stars" 67 --> 70
    line [68, 69, 69]
```

2026-11-13 68 → 2026-12-12 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `502d7d9ddb47` · [字段定义](../../DATASET.md)*
