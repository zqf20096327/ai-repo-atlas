# corveil/crow

⭐ 22 · Swift · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/corveil/crow) · 个人维护

**自托管 Web 界面，并行管理多个 AI 编码 agent 的工单会话**

由 daemon（crowd）加 Web UI 构成的自托管工具：在各自独立的 git worktree 中并行运行 Claude Code、Codex、Cursor、OpenCode 等编码 agent，以 GitHub/GitLab/Jira 工单驱动——选取工单后自动创建 worktree、以工单内容为上下文启动 agent、更新看板状态并跟踪 PR 至合并，还能回复评审意见、对过期分支 rebase。需用户自行安装并登录 git、gh/glab 与 agent CLI，需 Swift 6 工具链从源码构建，暂无稳定版发布，仅支持 macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每个会话对应独立 git worktree，多 agent 并行互不干扰
- 从工单到 PR 合并的全流程跟踪，含评审回复与自动 rebase
- 技能以 Claude Code 插件（corveil-stack）形式提供
- 提供浏览器 Web UI 与可选 Tauri 桌面窗口，多客户端同连一个 daemon

## 适用场景

- 同时推进多张工单而不丢失各会话状态
- 让 agent 自主处理 PR 评审意见与分支落后
- 在自有机器上集中管理编码 agent 会话与看板

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Crow is a self-hosted daemon and web UI for running AI coding agents — Claude Code, Codex, Cursor, OpenCode and othe
> L5: **Why.** One coding agent in one terminal is easy. Five at once is not: each needs its own branch and checkout so th
> L7: **Who it's for.** Developers who already work with a coding agent and want to run several tickets at once without lo

## 星数曲线

```mermaid
xychart-beta
    title "corveil/crow 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-27 21 → 2026-12-26 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d91f82dcb736` · [字段定义](../../DATASET.md)*
