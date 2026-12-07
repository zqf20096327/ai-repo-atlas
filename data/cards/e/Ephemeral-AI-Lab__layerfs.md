# Ephemeral-AI-Lab/layerfs

⭐ 2,956 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护

**给 AI Agent 提供可写临时工作区的分层文件系统**

LayerFS 为每个 agent 挂载一个完整的可写 Workspace，底层共享已提交历史且不复制基础数据；每次工具调用或改动以去重 checkpoint 形式提交，可分支、回滚与合并，支持多 agent 并行协作。后端为 SQLite 或 PostgreSQL Store，通过 FUSE/NFS 挂载，提供 CLI、Node SDK 与 MCP server 共 85 个调用；Linux 与 macOS 运行，Windows 经 WSL2。当前为 2.0.0-rc.2 预发布，SQLite Normal profile 未声明断电持久性。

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

- 每 agent 独立可写 Workspace，提交去重 checkpoint，可分支/回滚/合并
- SQLite 与 PostgreSQL 双 Store 后端，SQLite 无需数据库服务器
- 内容分块去重存储：157 个快照存为 100 MB（README 自述数据）
- 提供 layerfs CLI、Node SDK 与 MCP server，共 85 个调用

## 适用场景

- 为并行运行的多个 agent 提供隔离文件工作区
- 记录 agent 每一步文件操作并随时回滚
- 多个机器上的 agent 共享同一份提交历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L8:  Workspace over shared committed history, does its work, commits what it changed,
> L95: To see agents use it, try **LayerFS × DSH**, the `dsh-layerfs` plugin for

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1942 --> 3048
    line [2034, 2705, 2730, 2738, 2746, 2750, 2776, 2803, 2814, 2820, 2827, 2831, 2833, 2841, 2851, 2852, 2881, 2889, 2896, 2902, 2904, 2910, 2924, 2942, 2949, 2954, 2956]
```

2026-11-07 2,034 → 2026-12-07 2,956（+922）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c468d1f964bc` · [字段定义](../../DATASET.md)*
