# morphz-ai/morphz

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/morphz-ai/morphz) · [官网](https://morphz.dev) · 组织维护 · 中文 README

**纯 Rust 编写的持久化 agent 结构化上下文运行时**

Morphz 是用纯 Rust 实现的 agent 运行时，将对话原始日志与活跃认知状态分离：模型负责语义推理与提案，确定性内核管理原子上下文事务（context_tx）、并发线程/目标、认知版本控制与原生 OS 沙箱。可单机以原生二进制运行（内嵌 SQLite、Web Dashboard、TUI），也可经 Docker 与外部 PostgreSQL 部署为多会话云服务，并通过 morphz-edge 节点做远程执行。提供 TypeScript SDK、进程内 Rust SDK 与 HTTP/WS 契约。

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

- 原子 context_tx 事务管理结构化工作记忆，原始日志保留用于溯源召回
- 单 Agent 并发推进多个因果 Thread/Objective，Frame 级乐观并发自动 rebase
- fail-closed 原生 OS 沙箱与 allow-once 审批、租约、Secret Store 隔离
- 随仓库发布双语研究预印本与 SHA-256 校验的冻结实验工件

## 适用场景

- 构建需要持久记忆与崩溃恢复的长周期 agent
- 跨多台设备共享同一 agent 认知状态并本地执行文件/工具操作
- 以原生 OS 沙箱约束 agent 的文件与 shell 权限
- 将领域工作流打包为 .hns 认知应用挂载到共享认知

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L33: **Morphz** is an open-source, pure-Rust agent runtime designed to run **standalone on a single machine** (single na
> L37: Most agent frameworks treat an ever-growing chat transcript as memory and bolt on vector search or lossy summarizat
> L46: |**Model & stack lock-in**|Coupled to one provider or Python framework|Model-agnostic native routing across **OpenA

## 星数曲线

```mermaid
xychart-beta
    title "morphz-ai/morphz 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-12-04 38 → 2027-01-02 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4fc8baee473b` · [字段定义](../../DATASET.md)*
