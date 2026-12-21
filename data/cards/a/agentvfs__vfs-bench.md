# agentvfs/vfs-bench

⭐ 24 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/agentvfs/vfs-bench) · [官网](https://agentvfs.org/benchmark) · 组织维护

**在模拟终端中以虚拟文件系统运行 AI Agent 基准测试**

VFS-Bench 在模拟终端环境中运行 Agent 基准测试，每个任务保留原始指令、数据与评分器。核心机制是把各类服务统一挂载为虚拟文件系统条目，Agent 通过 ls/grep/jq 等命令读取；MCP 工具被转换为 CLI，时钟与网络也随任务虚拟化，Agent 唯一的工具是一个 shell。以 Python 包安装，内置覆盖文件、消息、代码、数据库、搜索、商务等多类服务清单，另提供排行榜与引用条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将各类服务挂载为虚拟文件系统，用 ls/grep/jq 读取
- MCP 工具转换为 CLI，时钟与网络随任务虚拟化
- Agent 的唯一工具是 shell 的模拟终端环境
- 每个任务保留原始指令、数据与评分器

## 适用场景

- 为 AI Agent 跑基准测试并对比排行榜表现
- 在隔离的模拟环境中评估 Agent 操作外部服务的能力
- 构建自定义任务数据集来评测 Agent

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L23: VFS-Bench runs agent benchmarks in a simulated terminal. Each task keeps its
> L26: - **Virtual filesystem interface.** Every service is a mount, read with `ls`, `grep` and `jq`.

## 星数曲线

```mermaid
xychart-beta
    title "agentvfs/vfs-bench 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-10", "2026-12-21"]
    y-axis "stars" 16 --> 25
    line [17, 18, 21, 24, 24]
```

2026-11-22 17 → 2026-12-21 24（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `9d9542e965ce` · [字段定义](../../DATASET.md)*
