# Ephemeral-AI-Lab/layerfs

⭐ 2,942 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护

**给 agent 提供可写工作区与共享提交历史的文件系统**

LayerFS 是面向 agent 的文件系统层：每个 agent 通过 FUSE/NFS 挂载完整可写工作区，基于共享提交历史且不复制基础数据；每次工具调用可提交为去重检查点，支持分支、回退与合并，冲突提交按规则拒绝。Store 支持 SQLite 与 PostgreSQL 两种后端，提供 layerfs 命令、Node 包与 MCP server，沙箱可运行在宿主机、Docker、Apple container 或 Lima VM，并支持备份到 R2/MinIO。README 声明当前版本不具备断电持久性保障。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次工具调用可作为 Commit 保存，支持分支/回退/合并
- 内容分块去重存储，157 个快照占 100 MB
- 85 个调用以命令行、Node 包与 MCP server 三种形式提供
- Store 支持 SQLite 与 PostgreSQL 两种后端

## 适用场景

- 多个 agent 并行工作并共享同一份提交历史
- agent 每一步操作自动留检查点以便回退
- 新挂载即时携带依赖与被忽略文件，免去重装

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L95: To see agents use it, try **LayerFS × DSH**, the `dsh-layerfs` plugin for
> L199: it adds is putting them together for agents: every tool call gets a full

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1944 --> 3032
    line [2592, 2608, 2034, 2705, 2730, 2738, 2746, 2750, 2776, 2803, 2814, 2820, 2827, 2831, 2833, 2841, 2851, 2852, 2881, 2889, 2896, 2902, 2904, 2910, 2924, 2942]
```

2026-11-01 2,592 → 2026-12-04 2,942（+350）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cc0cddeb715f` · [字段定义](../../DATASET.md)*
