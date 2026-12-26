# Ephemeral-AI-Lab/layerfs

⭐ 3,472 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护 · 中文 README

**为 agent 提供可写工作区与共享提交历史的分层文件系统**

LayerFS 以 FUSE 文件系统形式为每个 agent 挂载完整的可写 Workspace，底层共享一份已提交历史；agent 并行工作，将改动以去重 checkpoint 提交，之后可分支、回退或合并。核心机制包括写时复制、内容寻址存储、冲突规则与自动检查点；支持 SQLite 单机 Store 与 PostgreSQL 共享 Store。提供 macOS/Linux 预编译二进制、源码构建、Node SDK 与 MCP server。声明尚无断电持久性保证。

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

- 每个 agent 挂载可写 Workspace，提交去重 checkpoint 后可分支/回退/合并
- 快照去重存储：157 个项目快照占 100 MB
- 跨机器共享无服务器 Store，支持多 agent 并行与冲突拒绝
- 提供 Node SDK（@layerfs/node）与 MCP server，附三个 agent skill

## 适用场景

- 多个 coding agent 并行开发同一项目并各自提交改动
- 为每个任务 fork 一个分支并保留评分最优结果
- 让新环境挂载即含已安装依赖，免去重复安装

## 场景标签

 · 领域:AI 基础设施/文件系统

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L24:  fs calls go straight into the Store as Commits; each Bash call mounts a Workspace, runs, commits and unmounts
> L33:  03 · Multiagent Coordination

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2835 --> 3492
    line [2889, 2896, 2902, 2904, 2910, 2924, 2942, 2949, 2954, 2956, 2966, 2976, 2982, 2983, 3119, 3225, 3270, 3282, 3296, 3307, 3324, 3336, 3354, 3378, 3410, 3429, 3438]
```

2026-11-27 2,889 → 2026-12-26 3,438（+549）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e4392acb1b17` · [字段定义](../../DATASET.md)*
