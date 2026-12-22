# morphz-ai/morphz

⭐ 39 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/morphz-ai/morphz) · [官网](https://morphz.dev) · 组织维护 · 中文 README

**给 agent 开发者的结构化上下文运行时（Rust）**

纯 Rust 实现的 agent 运行时，用事务化的结构化认知状态（Mind Frames）替代聊天转录式记忆：模型提议 context_tx 原子事务，确定性内核执行演化、线程并发与跨设备调度；单机以原生二进制内嵌 SQLite 运行，也可用 Docker 加外部 PostgreSQL 部署为多实例云服务。带原生 OS 沙箱（macOS Seatbelt/Bubblewrap/Windows）、morphz-edge 远程执行节点、TypeScript 与 Rust SDK、Web Dashboard 与 TUI，附双语研究预印本与冻结评测工件。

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

- 原子 context_tx 事务管理结构化工作记忆，保留原始日志用于溯源召回
- 单 agent 多因果线程并发，Frame 级乐观并发自动重订基
- 原生 OS 沙箱（macOS/Linux/Windows）+ allow-once 审批 + Secret Store 隔离
- 仓库内置双语研究预印本与 SHA-256 校验的冻结评测工件

## 适用场景

- 单机本地跑长任务 agent 并跨设备接续执行
- 把 agent 认知状态部署为集中服务，执行留在各终端机器
- 为业务系统通过 SDK/HTTP-WS 接入 agent 运行时

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Structured Context Runtime for Durable Agents.
> L33: **Morphz** is an open-source, pure-Rust agent runtime designed to run **standalone on a single machine** (single na
> L189: |**L4 · Execution**|Native OS sandboxes, SSH / `morphz-edge`, Secret Store & LLM routing|`morphz/src/sandbox.rs` ·

## 星数曲线

```mermaid
xychart-beta
    title "morphz-ai/morphz 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 37 --> 40
    line [38, 39]
```

2026-11-23 38 → 2026-12-22 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4033df91dd31` · [字段定义](../../DATASET.md)*
