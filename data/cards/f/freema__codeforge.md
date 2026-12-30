# freema/codeforge

⭐ 15 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/freema/codeforge) · [官网](https://codeforge.tomasgrasl.cz) · 个人维护

**自托管编排后端：在 git 仓库上远程运行 AI CLI 会话并开 PR**

面向 git 仓库的 AI 代码工作编排后端：会话机制负责克隆仓库、运行所选 AI CLI（Claude Code / Codex / Cursor）、经 SSE 流式输出工具调用与每轮 token/费用，保留工作区支持追问、审查与手动创建 PR。提供 Server 模式（Redis 队列 + worker + API + React UI）与 CI 模式（GitHub Action / GitLab CI 步骤做自动 PR 审查）。README 明确说明当前无会话间沙箱隔离，安全责任由部署者承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轮会话支持原生恢复（claude --resume），保留完整上下文
- SSE 实时流式输出工具调用、计划进度与每轮 token/费用
- PR 仅在显式操作后创建，内置代码审查与 webhook 触发的 PR 审查
- 会话模板（Blueprints）与 cron 定时任务，按会话/租户的费用与配额跟踪

## 适用场景

- 远程运行 AI CLI 处理我的仓库代码并实时查看进度与 diff
- 通过 GitHub/GitLab webhook 对 PR 自动触发 AI 代码审查
- 用定时任务定期做整库审查和文档更新

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: CodeForge is a backend orchestrator for AI-powered code work over git repositories. A **session** is a stateful wor
> L15: **Two modes:** Server (queue + workers + API + UI) or **CI Action** (self-contained GitHub Action / GitLab CI step 

## 星数曲线

```mermaid
xychart-beta
    title "freema/codeforge 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `113592e9c4c1` · [字段定义](../../DATASET.md)*
