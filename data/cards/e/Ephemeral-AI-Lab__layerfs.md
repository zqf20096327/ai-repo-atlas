# Ephemeral-AI-Lab/layerfs

⭐ 3,626 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护 · 中文 README

**给 agent 提供可写工作区与共享提交历史的文件系统**

LayerFS 以 FUSE 文件系统形式为 agent 挂载完整可写 Workspace，底层共享已提交历史且不复制基础数据；每次 Bash 调用即挂载-运行-提交-卸载。多个 agent 可在不同机器上并行工作，提交去重为 checkpoint，支持分支、回退、递归 fork 与冲突拒绝。提供 SQLite/PostgreSQL 两种 Store、CLI（十类命令族）、Node SDK 与 MCP server。支持 macOS、Linux 与 Windows WSL2；声明尚不保证断电持久性。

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

- 每个 agent 独立可写 Workspace，基于共享提交历史免复制
- 提交去重存储：157 个快照 100 MB，附带基准数据（存储、挂载延迟、标准工具性能）
- 多 agent 协调：一项目多分支、提交冲突拒绝、递归 fork 并按评分保留最优
- 提供三个 agent 技能：develop/contribute/maintain-layerfs，并附 CLI、Node SDK 与 MCP server

## 适用场景

- 多个 coding agent 并行处理同一项目并合并各自的提交
- 为每个任务快速 fork 独立沙盒分支并回退实验
- 复用已安装依赖的挂载环境，避免重复安装包

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L76: Three skills teach your coding agent to use LayerFS:
> L94: one). The families are `home`, `machine`, `store`, `backup`, `project`, `branch`,

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2839 --> 3697
    line [2910, 2924, 2942, 2949, 2954, 2956, 2966, 2976, 2982, 2983, 3119, 3225, 3270, 3282, 3296, 3307, 3324, 3336, 3354, 3378, 3410, 3429, 3438, 3472, 3499, 3571, 3626]
```

2026-12-02 2,910 → 2026-12-31 3,626（+716）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `faece7743099` · [字段定义](../../DATASET.md)*
