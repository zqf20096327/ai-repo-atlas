# swedishembedded/sven

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/swedishembedded/sven) · [官网](https://agentsven.com) · 组织维护

**键盘驱动的终端 AI 编码 Agent，交互 TUI 与 CI 无头运行**

Rust 编写的终端 AI Agent：用自然语言下达任务，读取代码、运行命令、写文件、搜索网页并委派子任务，支持交互 TUI 与 CI 无头两种运行面，二者共用同一层次状态机内核。功能覆盖 agent/research/plan 模式、文件/shell/GDB/web 等工具与子代理委派、跨会话持久记忆与项目知识、MCP 客户端/服务器与编辑器 ACP，并提供 sven-sdk 将内核嵌入自有应用、以 YAML 定义 agent 的 harness。可登录自有账号免管 provider key，也可用本地 brain 服务器或自备 API key。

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

- 30+ 模型 provider 接入，含本地 brain 服务器与自备 key
- TUI、无头 CI、ACP、MCP 共用一个状态机内核
- harness 以 YAML 定义任务，支持 validate/inspect/replay
- sven-sdk 可将内核嵌入自有应用

## 适用场景

- 在终端里让 Agent 自主完成代码阅读、修改与命令执行
- 在 CI 中无头运行代码审查或任务流
- 用本地模型离线运行 Agent，数据不出本机
- 并行多代理批量提升模块测试覆盖率

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A keyboard-driven AI agent for the terminal.** Built in Rust, sven works as
> L15: Give sven a task in plain English. It reads your code, runs commands, writes
> L110: - **More than thirty model providers**, MCP client and server, and ACP for editors.

## 星数曲线

```mermaid
xychart-beta
    title "swedishembedded/sven 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-02"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-12-03 34 → 2027-01-02 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `309fe6a3d717` · [字段定义](../../DATASET.md)*
