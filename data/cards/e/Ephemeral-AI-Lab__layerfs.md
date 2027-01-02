# Ephemeral-AI-Lab/layerfs

⭐ 3,656 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护 · 中文 README

**为 AI agent 提供可写临时工作区与共享提交历史的文件系统**

LayerFS 以 FUSE 文件系统形式为每个 agent 挂载完整可写的 Workspace，底层共享已提交历史，采用写时复制与去重块存储，不复制基础数据。agent 并行工作后仅提交变更，可进行分支、回退与合并，冲突提交被拒绝。提供 CLI（含 10 个命令族）、Node SDK（@layerfs/node）与 MCP server，以及三个供编码 agent 使用的技能。支持 SQLite 与 PostgreSQL 两种 Store，官方称尚不保证断电持久性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 挂载独立可写 Workspace，共享去重提交历史，可分支/回退/合并
- 存储去重：10 个项目的 node_modules 166 MB，官方基准 30.1× 小于整文件复制
- 提供 CLI、Node SDK（@layerfs/node）与 MCP server 三种接入方式
- 三个 coding agent 技能：develop/contribute/maintain-in-layerfs

## 适用场景

- 多个 agent 并行开发同一项目并各自提交变更
- agent 任务失败时回退到检查点或分支探索不同方案
- 多个机器上的 agent 共享同一个 Store 协作

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L88: Three skills teach your coding agent to use LayerFS:
> L104: Every call names its caller (`--caller <name>` or `LAYERFS_CALLER`) and answers in text,

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2871 --> 3727
    line [2942, 2949, 2954, 2956, 2966, 2976, 2982, 2983, 3119, 3225, 3270, 3282, 3296, 3307, 3324, 3336, 3354, 3378, 3410, 3429, 3438, 3472, 3499, 3571, 3626, 3656, 3656]
```

2026-12-04 2,942 → 2027-01-02 3,656（+714）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `56525f4aa92b` · [字段定义](../../DATASET.md)*
