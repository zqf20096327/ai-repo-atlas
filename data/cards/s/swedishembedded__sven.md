# swedishembedded/sven

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/swedishembedded/sven) · [官网](https://agentsven.com) · 组织维护

**终端键盘驱动的 Rust 编码 AI Agent**

用 Rust 编写的终端 AI Agent：以交互式 TUI 和 headless/CI 两种形态运行，基于层级状态机内核，模型只提议动作、不驱动执行。给一句自然语言任务，它读取代码、运行命令、写文件、搜索网页并委派子 Agent。提供 agent/research/plan 三种模式、跨会话记忆与技能、YAML harness 定义 Agent、sven-sdk 嵌入内核，支持 30 多个模型 provider、MCP 与 ACP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 交互与 headless/CI 两种运行形态共用同一状态机内核
- agent/research/plan 模式与审批机制、跨会话持久记忆
- YAML harness 定义与 validate/inspect/explain/replay 命令
- sven-sdk 可将内核嵌入自有应用，支持 MCP 客户端/服务端与 ACP

## 适用场景

- 在终端里让 AI 自主完成读代码、改文件、跑命令的任务
- 用 Markdown workflow 文件在 CI 中无人值守跑 Agent
- 接入本地模型在离线环境运行编码 Agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A keyboard-driven AI agent for the terminal.** Built in Rust, sven works as
> L27: |**sven** (this repository)|**Runs the agent.** A terminal AI agent that reads code, runs tools and works through t
> L61: - **More than thirty model providers**, MCP client and server, and ACP for editors.

## 星数曲线

```mermaid
xychart-beta
    title "swedishembedded/sven 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-10", "2026-12-22"]
    y-axis "stars" 33 --> 36
    line [35, 34, 35, 35]
```

2026-11-23 35 → 2026-12-22 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2ebd3791ae99` · [字段定义](../../DATASET.md)*
