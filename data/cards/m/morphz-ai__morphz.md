# morphz-ai/morphz

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/morphz-ai/morphz) · [官网](https://morphz.dev) · 组织维护 · 中文 README

**为持久化 agent 提供结构化上下文事务与沙箱执行的 Rust 运行时**

Morphz 是一个纯 Rust 编写的开源 agent 运行时，用事务化的结构化认知状态（Mind Frames）替代聊天记录式记忆：模型提出 context_tx 事务来演化工作记忆，确定性内核负责并发线程、目标调度、跨设备执行与原生 OS 沙箱隔离。可单机以原生二进制（内嵌 SQLite、Web Dashboard、TUI）运行，也可经 Docker 与外部 PostgreSQL 部署为多会话云服务，并通过 morphz-edge 节点做远程执行。提供 TypeScript SDK、Rust SDK 与 HTTP/WS 接口，附中英双语研究预印本与冻结的评测工件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原子 context_tx 事务管理结构化工作记忆，原始日志保留只读溯源
- 单 agent 并发推进多个因果 Thread 与 Objective，带崩溃恢复与乐观并发
- 原生 OS 沙箱（macOS Seatbelt、Linux、Windows）与 allow-once 审批的安全模型
- 单机原生二进制与 Docker + PostgreSQL 云部署两种形态，提供 TS/Rust SDK

## 适用场景

- 在单机或跨多台设备上运行带持久记忆的 agent
- 部署多会话 agent 服务，用 PostgreSQL 共享租约与网关隔离
- 通过 SDK 将 agent 认知状态接入自有业务栈

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Structured Context Runtime for Durable Agents.
> L33: **Morphz** is an open-source, pure-Rust agent runtime designed to run **standalone on a single machine** (single na

## 星数曲线

```mermaid
xychart-beta
    title "morphz-ai/morphz 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-12-03 38 → 2027-01-01 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `614154247807` · [字段定义](../../DATASET.md)*
