# awakenworks/awaken

⭐ 102 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/awakenworks/awaken) · [官网](https://awakenworks.com) · 组织维护

**自托管持久化 AI Agent 平台，可内嵌 Rust SDK 运行**

自托管的持久化 AI Agent 平台与内嵌 Rust SDK：提供可崩溃恢复的持久 Session、工具调用的人工审批门控、隔离沙箱、不可变 Agent 发布，以及 Managed Agents、AI SDK、AG-UI、A2A、MCP 多协议接口。采用单执行核心两种模式：自托管平台（单二进制/Docker Compose/Kubernetes Helm）或把 awaken-runtime 直接嵌入 Rust 进程而无需独立守护进程。Linux/macOS/Windows 提供签名发布档案与容器镜像，本地启动使用 BYOK 凭据、无需云账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化 Session 与崩溃恢复，中断工作按恢复策略续跑
- 工具审批门控：允许/拒绝/等待人工决定后继续
- 多协议接口：Managed Agents、Vercel AI SDK/AG-UI、MCP、A2A、ACP
- 单执行核心两种部署：自托管平台或内嵌 awaken-runtime Rust SDK

## 适用场景

- 在自己的基础设施上运行带审批与沙箱的长时 AI Agent
- 为 Rust CLI/桌面应用嵌入持久化 Agent 执行核心
- 搭建需要会话恢复与多人审批的内部 Agent 平台

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted durable AI agent platform & embedded Rust SDK.**
> L24:  (single binary, Docker Compose, or Kubernetes Helm chart) or embed `awaken-runtime`
> L31: |**Self-Hosted Platform**|Building an AI product or internal platform in TypeScript, Python, Go, or Rust and wantin

## 星数曲线

```mermaid
xychart-beta
    title "awakenworks/awaken 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-27", "2026-12-05"]
    y-axis "stars" 96 --> 103
    line [99, 97, 100, 101, 102, 102]
```

2026-11-02 99 → 2026-12-05 102（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e84d1857d063` · [字段定义](../../DATASET.md)*
