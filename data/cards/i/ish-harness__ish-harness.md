# ish-harness/ish-harness

⭐ 8 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ish-harness/ish-harness) · [官网](https://ish-harness.github.io/) · 个人维护

**给开发者的 Rust agent 运行时与持久化工作流引擎（6 语言 SDK）**

ISH 是以 Rust 内核实现的 AI agent 运行时，供开发者构建使用工具的 agent 与持久化工作流。通过 Rust、Python、TypeScript、Go、C#、Java 六个 SDK 暴露同一运行时，提供 ContextStore/MemoryStore 持久状态、SQLite WAL 耐久化、沙盒文件系统与权限检查、可重放的工作流步骤与审批恢复，以及 MCP/ACP/A2A/AG-UI 协议适配。可选 ish-server 提供控制面 HTTP/SSE 服务与 SQLite 检查 CLI；SDK 应用可不依赖该服务器运行。安装途径为各语言包管理器或从源码 cargo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六语言 SDK（Rust/Python/TypeScript/Go/C#/Java）共享同一 Rust 内核
- 持久化 agent 状态与 SQLite WAL 耐久化（会话、检查点、审批）
- 沙盒文件系统、WASI/进程执行与权限检查
- MCP、ACP、A2A、AG-UI 协议适配；可选 ish-server 控制面

## 适用场景

- 用自己熟悉的语言构建可持久化、可恢复的多步 agent 工作流
- 部署集中式控制面以检视 agent 运行痕迹与工作流状态
- 以只读模式用命令行运行单次 LLM 任务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: **ISH (Isolated State Harness)** is a Rust-powered runtime for building tool-using AI agents and durable workflows.
> L19: The shared Rust workspace provides execution and state operations. Six language SDKs expose those operations throug
> L35: - **Six SDKs connected to the Rust core**: Rust, Python, TypeScript, Go, C#, and Java. The conformance suite has 15

## 星数曲线

```mermaid
xychart-beta
    title "ish-harness/ish-harness 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-17", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 6, 7, 8, 8]
```

2026-12-07 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c3a474bac3a1` · [字段定义](../../DATASET.md)*
