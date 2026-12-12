# Ephemeral-AI-Lab/layerfs

⭐ 2,983 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护

**给 AI agent 提供可写工作区与共享提交历史的文件系统**

基于 FUSE 的文件系统层：每个 agent 挂载一个完整可写的 Workspace，工作在共享的提交历史之上，无需复制基础数据。agent 并行工作后以去重检查点形式提交变更，支持分支、回退与合并，并提供冲突规则。提供 CLI 命令族（home/machine/store/branch/commit 等）、Node 包与 MCP server，Store 支持 SQLite 和 PostgreSQL。当前为 2.0.0-rc.2 预发布版本，README 声明尚未提供断电持久性保证，2.0 与 1.1.0 不兼容。支持 macOS、Linux 与 Windows（WSL2）。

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

- 每个 agent 独立可写 Workspace，共享去重提交历史
- 提交式检查点，支持分支、回退与合并及冲突检测
- Store 支持 SQLite（单机）与 PostgreSQL（多机共享）
- 提供 CLI、Node 包（@layerfs/node）与 MCP server

## 适用场景

- 多个 coding agent 在同一项目上并行开发
- 给每个 agent 任务创建独立分支并合并结果
- 为 agent 环境提供免重装依赖的即时挂载

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L33:  03 · Multiagent Coordination
> L109: (`@layerfs/node`) and an MCP server: see api/.

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2727 --> 3005
    line [2750, 2776, 2803, 2814, 2820, 2827, 2831, 2833, 2841, 2851, 2852, 2881, 2889, 2896, 2902, 2904, 2910, 2924, 2942, 2949, 2954, 2956, 2966, 2976, 2982]
```

2026-11-13 2,750 → 2026-12-12 2,982（+232）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2a5657a54439` · [字段定义](../../DATASET.md)*
