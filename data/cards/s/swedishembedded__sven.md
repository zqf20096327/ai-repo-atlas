# swedishembedded/sven

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/swedishembedded/sven) · [官网](https://agentsven.com) · 组织维护

**给开发者用的键盘驱动终端 AI 编码 Agent**

用 Rust 编写的终端 AI Agent，以交互式 TUI 和无头 CI 运行器两种形态工作，同一状态机内核驱动所有入口。给一段自然语言任务后，它读取代码、运行命令、写文件、搜索网页、通过子 Agent 分派子任务，也可由 Markdown 工作流文件驱动。支持 30 余个模型供应商、MCP 客户端/服务器与 ACP 编辑器接入，提供 sven-sdk 将内核嵌入自有应用，harness 以 YAML 定义可验证的 Agent 程序。模型须经 sven 账号、自备 API key 或本地 brain 服务提供。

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

- TUI 与 CI 无头运行共享同一分层状态机内核，模型提议动作但不驱动执行
- agent/chat/research/plan/sdlc 五种模式与审批机制
- 30 余个模型供应商、MCP 双端、ACP 编辑器接入
- sven-sdk 嵌入内核 + YAML harness 定义与验证（run/validate/inspect/replay）

## 适用场景

- 在终端里用自然语言完成代码阅读、修改与命令执行
- 在 CI 中用 Markdown 工作流文件无头运行 Agent 任务
- 通过本地 brain 服务让 Agent 完全离线运行模型
- 用 sven-sdk 把 Agent 内核嵌入自己的应用

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: Give sven a task in plain English. It reads your code, runs commands, writes
> L61: - **More than thirty model providers**, MCP client and server, and ACP for editors.

## 星数曲线

```mermaid
xychart-beta
    title "swedishembedded/sven 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-25", "2026-12-10", "2026-12-12"]
    y-axis "stars" 33 --> 36
    line [35, 34, 35, 35]
```

2026-11-13 35 → 2026-12-12 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9a0f9eb1d874` · [字段定义](../../DATASET.md)*
