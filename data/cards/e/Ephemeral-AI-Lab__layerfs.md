# Ephemeral-AI-Lab/layerfs

⭐ 3,429 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护

**为 agent 提供可写临时工作区与共享提交历史的文件系统**

基于 FUSE 的文件系统层：每个 agent 挂载一个完整可写的 Workspace，写入直接以 Commit 形式进入内容寻址存储；提交按块去重，支持分支、回退与合并，多 agent 并行工作并检测冲突。支持 macOS、Linux 及 Windows（WSL2），Store 可用单机 SQLite 或共享 PostgreSQL；提供 CLI、Node SDK 与 MCP server。维护者声明 2.0 为源码发布且尚未声明断电持久性。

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

- 每个 agent 挂载完整可写 Workspace，无需复制基础数据
- 提交按内容寻址去重，157 个快照占 100 MB
- 分支/合并/冲突检测支持多 agent 并行协作
- 提供 CLI、Node SDK（@layerfs/node）与 MCP server

## 适用场景

- 让多个编码 agent 在同一项目上并行工作并合并改动
- 为每个任务分配独立分支与沙箱进行构建测试
- 将已安装依赖随挂载提供，避免重复安装环境

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L24:  fs calls go straight into the Store as Commits; each Bash call mounts a Workspace, runs, commits and unmounts
> L70: Two skills teach your coding agent to use LayerFS:

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2827 --> 3483
    line [2881, 2889, 2896, 2902, 2904, 2910, 2924, 2942, 2949, 2954, 2956, 2966, 2976, 2982, 2983, 3119, 3225, 3270, 3282, 3296, 3307, 3324, 3336, 3354, 3378, 3410, 3429]
```

2026-11-26 2,881 → 2026-12-25 3,429（+548）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `c40ed93a96a7` · [字段定义](../../DATASET.md)*
