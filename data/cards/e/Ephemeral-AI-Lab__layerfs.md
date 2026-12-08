# Ephemeral-AI-Lab/layerfs

⭐ 2,966 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护

**为 AI Agent 提供可写工作区与共享提交历史的分层文件系统**

LayerFS 是面向 agent 的文件系统层：每个 agent 挂载一个完整可写的 Workspace，底层不复制基线数据，写入进入自身 overlay，提交时以内容分块去重方式保存为 Commit。多个 agent 可并行工作，支持分支（Branch）、递归 fork、合并与冲突拒绝（含 .lww 规则），Store 后端支持 SQLite 与 PostgreSQL，备份到 Cloudflare R2/MinIO，提供 CLI、Node 包与 MCP server 共 85 个调用。限制：不承诺掉电持久性，FUSE 视图省略部分 POSIX 节点类型，顺序写性能低于对比基线。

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

- 每个 agent 挂载完整可写 Workspace，写入保存为去重 Commit
- 多 agent 并行：分支、递归 fork、合并、冲突拒绝与 .lww 规则
- Store 支持 SQLite 与 PostgreSQL，备份至 Cloudflare R2/MinIO
- 统一调用表：CLI、Node 包与 MCP server，85 个调用

## 适用场景

- 多个 agent 并行修改同一项目文件时的分支与合并
- agent 每步操作自动生成可回溯的 checkpoint
- 新挂载即时带上依赖与被忽略文件，避免重复安装

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L96: To see agents use it, try **LayerFS × DSH**, the `dsh-layerfs` plugin for

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2680 --> 2981
    line [2705, 2730, 2738, 2746, 2750, 2776, 2803, 2814, 2820, 2827, 2831, 2833, 2841, 2851, 2852, 2881, 2889, 2896, 2902, 2904, 2910, 2924, 2942, 2949, 2954, 2956, 2956]
```

2026-11-08 2,705 → 2026-12-08 2,956（+251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ceb2fcb78811` · [字段定义](../../DATASET.md)*
