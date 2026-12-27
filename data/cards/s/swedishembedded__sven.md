# swedishembedded/sven

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/swedishembedded/sven) · [官网](https://agentsven.com) · 组织维护

**给终端用户的键盘驱动 AI 编码 Agent，可交互或 CI 无头运行**

Rust 编写的终端 AI Agent：用自然语言下达任务后读取代码、运行命令、写文件、搜索网页，并通过 task 工具把子任务委派给 sub-agent。控制流为分层状态机，模型只提议动作、不驱动执行；TUI、无头运行、ACP、MCP 共用同一内核。支持 30+ 模型提供商、MCP 客户端/服务器、编辑器 ACP，sven-sdk 可将内核嵌入自有应用，harness 以 YAML 定义 agent 并可验证/回放。可用安装脚本装，或用 Rust 工具链从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 与无头 CI 两种运行面共用同一 HSM 内核，模型提议动作、状态机驱动执行
- agent/research/plan 三种模式与审批机制
- 30+ 模型提供商、MCP client/server、编辑器 ACP
- sven-sdk 内嵌内核，YAML harness 定义并验证 agent 运行

## 适用场景

- 在终端里让 AI 自主完成改代码、跑命令、写文件的任务
- 在 CI 中用 stdin/管道无头运行代码审查或任务
- 配置本地模型后离线运行 agent，数据不出本机
- 把 agent 能力嵌入自己的应用（sven-sdk）

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A keyboard-driven AI agent for the terminal.** Built in Rust, sven works as
> L26: |**sven** (this repository)|**Runs the agent.** A terminal AI agent that reads code, runs tools and works through t
> L60: - **More than thirty model providers**, MCP client and server, and ACP for editors.

## 星数曲线

```mermaid
xychart-beta
    title "swedishembedded/sven 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-27"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-28 34 → 2026-12-27 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3162a801ff9e` · [字段定义](../../DATASET.md)*
