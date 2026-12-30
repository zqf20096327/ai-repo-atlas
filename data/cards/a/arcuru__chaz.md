# arcuru/chaz

⭐ 69 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/arcuru/chaz) · [官网](https://chaz.is) · 个人维护

**实验性 AI Agent 编排器：终端/脚本/Matrix/Discord 中运行代理**

基于 Eidetica 构建的实验性 AI agent 编排器，可从本地终端（TUI）、脚本或 Matrix/Discord 对话运行同一个 agent，支持工具调用、定时任务与持久可共享会话。配置经由本地 YAML 指定 Eidetica 连接、执行角色与模型后端，agent 配置存放在 Agent DB；聊天桥接（chaz-matrix/chaz-discord）需与执行器分开运行。README 明确声明处于实验阶段，API、配置与磁盘状态可能变更。开发流程使用 Nix 与 Cargo 测试，文档以 mdBook 构建。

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

- 同一 agent 可在 TUI、单次 prompt、Matrix/Discord 多种入口运行
- 支持工具调用、定时任务与持久可共享会话
- 配置分离：执行器与聊天桥接独立运行，凭据不入执行器配置
- Nix 开发环境与 Cargo 测试、LCOV 覆盖率工作流

## 适用场景

- 在本地终端通过对话运行带工具的 agent
- 把 agent 接入 Matrix/Discord 频道参与对话
- 为 agent 配置定时任务并与他人共享会话

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Chaz is an experimental AI agent orchestrator built on Eidetica. Run an agent from a local terminal, a script, or a 
> L9: Follow Getting Started to install Chaz, provision a local Eidetica login, and create your first Living Agent. Chaz d

## 星数曲线

```mermaid
xychart-beta
    title "arcuru/chaz 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-30"]
    y-axis "stars" 67 --> 70
    line [68, 69, 69]
```

2026-12-01 68 → 2026-12-30 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f88c37c43114` · [字段定义](../../DATASET.md)*
