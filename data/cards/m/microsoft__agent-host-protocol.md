# microsoft/agent-host-protocol

⭐ 513 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/microsoft/agent-host-protocol) · [官网](https://microsoft.github.io/agent-host-protocol/) · 组织维护

**AI agent 会话多客户端同步状态协议，配六语言客户端库**

Agent Host Protocol (AHP) 定义便携式独立 sessions server 与客户端之间的通信协议，多个客户端可连接并看到同步的 agent 会话状态视图，机制包括不可变状态、纯 reducer 与 write-ahead 调和。提供 Rust、TypeScript、Kotlin、Go、Swift、.NET 六种客户端 SDK，部分 SDK 含 MultiHostClient 支持同时连接多主机；列有 VS Code、CLI、TUI、Web 等客户端与多个开源服务端实现，MIT 许可，文档版本化发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定义多客户端同步会话状态的协议规范
- Rust/TypeScript/Kotlin/Go/Swift/.NET 六语言客户端库
- MultiHostClient 支持同时连接两个以上主机
- 列有 ahpd、pi-ahp、hydra-ahp 等多个开源服务端实现

## 适用场景

- 让多个客户端同时查看同一 AI agent 会话
- 为编码 agent 构建暴露会话的 AHP 主机
- 通过 WebSocket 将 agent 会话接入 Slack/Telegram 等渠道

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A synchronized, multi-client state protocol for AI agent sessions.
> L9: The Agent Host Protocol (AHP) defines how a portable, standalone sessions server communicates with its clients. Mult
> L22: The Rust, Swift, Go, and .NET SDKs ship a `MultiHostClient` for talking to two or more hosts at once (single-host c

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agent-host-protocol 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 449 --> 518
    line [454, 460, 462, 463, 465, 466, 468, 470, 474, 478, 479, 481, 485, 489, 492, 496, 497, 501, 506, 510, 513, 513]
```

2026-11-15 454 → 2026-12-14 513（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9189b9441bb4` · [字段定义](../../DATASET.md)*
