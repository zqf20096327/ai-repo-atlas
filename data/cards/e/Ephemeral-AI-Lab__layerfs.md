# Ephemeral-AI-Lab/layerfs

⭐ 3,626 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Ephemeral-AI-Lab/layerfs) · [官网](https://layerfs.ai/) · 组织维护

**给 AI agent 提供可写工作区与共享提交历史的文件系统**

基于 FUSE 的文件系统层：每个 agent 挂载一个完整的可写 Workspace，底层共享同一份提交历史（Store），采用内容寻址与去重存储，提交时只记录变更块。支持多 agent 并行工作、分支、回滚与合并，冲突提交会被拒绝。提供 CLI（home/machine/store/branch/commit/file/sandbox/workspace 等命令族）、Node SDK 与 MCP server，附带三个供编码 agent 使用的技能。支持 macOS、Linux 与 Windows（WSL2），尚不声明断电持久性。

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

- 基于内容寻址与去重的检查点存储，快照仅记录新增块
- 多 agent 并行：一项目多分支、一分支多 agent，冲突提交被拒绝
- 提供 CLI、Node SDK（@layerfs/node）与 MCP server
- 三个 coding agent 技能：develop/contribute/maintain

## 适用场景

- 让多个 coding agent 在同一项目上并行开发互不覆盖
- 对 agent 的每次文件改动做检查点并可回滚/合并
- 依赖随挂载自带，免去环境重复安装

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  LayerFS is the substrate under your agents. Each one mounts a complete, writable
> L92: |`develop-in-layerfs`|Works on any project inside LayerFS: imports it once, then gives each task its own Branch, bu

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `008f03477f35` · [字段定义](../../DATASET.md)*
