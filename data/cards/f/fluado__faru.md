# fluado/faru

⭐ 18 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/fluado/faru) · [官网](https://fluado.com) · 个人维护

**AI agent 团队的 git 原生看板，卡片即 markdown 文件**

faru 是一个本地运行的 git 原生看板：每张卡片是 backlog/ 目录下的 markdown 文件（含 YAML frontmatter），agent 创建和修改卡片，看板界面实时渲染，支持拖拽、里程碑进度追踪与完成卡自动归档。通过 npx 运行，配置 autoSync 后经 enmetu 自动 commit/push/pull。可选的 Agent Dispatch 通过驱动把卡片派发给 AI 编码 agent（Antigravity/Cursor 走 CDP，Claude Code 走 CLI），Skills 以 markdown 定义、可按 phase 链式执行，并有 verify 审计环节；Dojo 提供基于 cron 的定期 kata 任务与 sweep 报告时间线（默认关闭、实验性）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 卡片为 backlog/ 下的 markdown 文件，数据存于 git，看板实时渲染
- Agent Dispatch 驱动把卡片派发给 Antigravity / Cursor / Claude Code
- Skills 以 markdown + frontmatter 定义模型、依赖文件与产物 glob，可链式执行
- Dojo 定时调度 kata 任务并生成 sweep 报告时间线（实验性，默认关闭）

## 适用场景

- 让 AI 编码 agent 通过卡片文件认领和推进开发任务
- 团队以 git 为唯一数据源协作管理看板
- 用 cron 定期让 agent 巡检项目并生成报告

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Built for teams where agents do the work and humans steer. Agents create and manage cards as markdown files, the boa
> L172: ### Agent Dispatch — Antigravity / Cursor / Claude Code (optional)
> L176: faru ships with drivers that dispatch cards to an AI coding agent:

## 星数曲线

```mermaid
xychart-beta
    title "fluado/faru 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d3d95ed933d9` · [字段定义](../../DATASET.md)*
