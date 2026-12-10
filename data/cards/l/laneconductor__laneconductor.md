# laneconductor/laneconductor

⭐ 15 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/laneconductor/laneconductor) · [官网](https://laneconductor.com) · 个人维护

**用 Claude Code 管理 AI 开发工作流的插件：计划落盘 git + 看板**

面向使用 AI 编码代理的开发者的 Claude Code 插件：每项工作是一个 track（由 index/spec/plan/test/conversation 等 Markdown 文件组成，存于 git 仓库 conductor/tracks/ 目录），Claude 按计划—实现—评审—质量门—合并的泳道流程管理这些 track，无数据库、无后台进程。由一个基础插件与两个可选插件（并行 worktree 连接器、看板脚本）构成，另含只读 plan-reviewer 子代理与部署插件。可选插件需 Node.js 20+；旧的 Postgres 版本置于 v1-legacy 标签，不再维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- track 状态以纯 Markdown 文件保存在 git 仓库，无数据库与后台进程
- Plan/Implement/Review/Quality Gate/Merge 五段泳道流程
- 基础插件仅 Markdown；可选并行插件提供 worktree 冲突检查写入与 track-runner 子代理
- 看板插件生成静态页面加 board.json 快照，含隐私扫描

## 适用场景

- 在代码动工前把计划以文件形式写进仓库并留存
- 用 Claude Code 按泳道流程推进并合并多个开发任务
- 在 git worktree 中并行处理互不冲突的 track
- 为项目生成看板快照查看各 track 进度

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: LaneConductor is Claude plus git, with optional add-ons. Each piece of work is a **track**: a folder under
> L17: - **Three plugins from one marketplace.** The base, `laneconductor`, is Markdown only and works alone: the skill (t
> L55: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "laneconductor/laneconductor 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-05 15 → 2026-12-10 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eb14b5a6eae5` · [字段定义](../../DATASET.md)*
