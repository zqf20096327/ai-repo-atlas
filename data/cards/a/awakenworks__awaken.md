# awakenworks/awaken

⭐ 104 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/awakenworks/awaken) · [官网](https://awakenworks.com) · 组织维护 · 中文 README

**自托管持久化 AI agent 运行时，多协议接入共享会话**

用 Rust 编写的自托管 AI agent 运行时：发布 Agent 后，多个接入面共享同一持久化 Session——后端经 Managed Agents（Anthropic 官方 SDK 风格）、前端经 Vercel AI SDK/AG-UI、工具经 MCP、多智能体经 A2A/ACP，也可内嵌 awaken-runtime 于 Rust 进程。提供崩溃恢复、人工审批、声明式工具状态机与沙箱隔离；单二进制+SQLite 本地起步，可经 Helm 扩展到 Kubernetes。面向需自托管 agent 基础设施的开发者与团队。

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

- 一个持久 Session 投影到 Managed Agents / AI SDK / AG-UI / MCP / A2A / ACP 多协议
- 崩溃恢复、人工审批、声明式工具状态机与 Namespace/Container/K8s 沙箱分级
- 单二进制内置 Console（运行时无需 Node.js），BYOK 无需云账号
- Kani 形式化证明、TLA+ 模型与 Cosign 签名发布

## 适用场景

- 自托管部署可持久化、可恢复的 agent 服务
- 给高风险工具调用加人工审批与沙箱隔离
- React/Next.js 前端通过 Vercel AI SDK 接入同一会话
- 在 Rust 应用内嵌运行时而不起独立守护进程

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Self-hosted, cloud-native AI agent runtime — built in Rust, usable from any stack.**
> L7: Publish an Agent once and share **one durable Session** across **Managed Agents** (Python / TypeScript / Go / Java b
> L20: - **One Agent, one durable Session, every standard protocol.** Ships as a single Rust binary (no Rust or Node.js ru

## 星数曲线

```mermaid
xychart-beta
    title "awakenworks/awaken 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-09", "2026-12-22", "2026-12-23"]
    y-axis "stars" 100 --> 105
    line [101, 102, 103, 104, 104]
```

2026-11-24 101 → 2026-12-23 104（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `addf6c8b8a51` · [字段定义](../../DATASET.md)*
