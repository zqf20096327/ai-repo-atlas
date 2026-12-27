# Ephemeral-AI-Lab/layerfs

⭐ 3,499 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护

**为 agent 提供可写工作区与共享提交历史的分层文件系统**

LayerFS 是一个基于 FUSE 的文件系统工具（macOS/Linux/Windows WSL2 可用）：每个 agent 挂载一个完整可写的 Workspace，运行在其上的操作以提交形式写入去重的共享 Store，支持分支、回退、合并与冲突规则，多台机器可共享同一无服务器 Store。通过 curl 脚本安装，提供 CLI 命令族、Node SDK 与 MCP server，附带三个供 coding agent 使用的技能（skills），支持 SQLite 与 PostgreSQL 两种 Store。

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

- 每个 agent 一个可写 Workspace，提交为去重检查点，支持分支/回退/合并
- 多机 agent 共享同一 Store，提交冲突按 .lww 规则拒绝
- 三个 coding agent 技能：develop-in-layerfs / contribute-to-layerfs / maintain-layerfs
- 提供 CLI、Node SDK（@layerfs/node）与 MCP server 接入方式

## 适用场景

- 让多个 coding agent 并行工作并协调提交到同一项目
- 为每个 agent 任务 instant fork 独立分支并保留最优结果
- 避免 agent 每次任务重复安装依赖（挂载即含依赖）

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L64: Or hand this prompt to your coding agent:
> L80: |`develop-in-layerfs`|Works on any project inside LayerFS: imports it once, then gives each task its own Branch, bu

## 星数曲线

```mermaid
xychart-beta
    title "Ephemeral-AI-Lab/layerfs 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2839 --> 3529
    line [2896, 2902, 2904, 2910, 2924, 2942, 2949, 2954, 2956, 2966, 2976, 2982, 2983, 3119, 3225, 3270, 3282, 3296, 3307, 3324, 3336, 3354, 3378, 3410, 3429, 3438, 3472]
```

2026-11-28 2,896 → 2026-12-27 3,472（+576）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `86ca5a6be302` · [字段定义](../../DATASET.md)*
