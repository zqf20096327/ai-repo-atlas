# corveil/crow

⭐ 22 · Swift · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/corveil/crow) · 个人维护

**自托管的 AI 编码 agent 并行会话管理器，基于 git worktree 与工单看板**

Crow 由守护进程 crowd 与 Web UI 组成：为每个工单创建独立 git worktree、启动编码 agent 并以工单为上下文，跟随 PR 直到合并，期间可自动回复评审、rebase 过期分支。通过 gh/glab/acli 驱动 GitHub、GitLab 或 Jira 看板并更新工单状态。所有 UI（浏览器、Tauri 桌面窗口、CLI）作为纯客户端连接 crowd 的 WebSocket/JSON-RPC 接口。需 Unix 主机、Swift 6 工具链、tmux 与已登录的 agent CLI，目前无稳定版，官方支持源码构建安装。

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

- 每个会话独立 git worktree，多 agent 并行互不干扰
- 从工单创建到 PR 合并的全流程跟踪与自动评审响应
- 支持 Claude Code、Codex、Cursor、OpenCode 等 agent 按会话选择
- 只读 MCP 服务器可让外部程序读取看板

## 适用场景

- 同时在多个工单上运行编码 agent 而不丢失进度
- 让 agent 自主处理 PR 评审意见与分支 rebase
- 以看板为中心管理 AI 编码会话的生命周期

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
    x-axis ["2026-11-22", "2026-12-03", "2026-12-21"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-22 21 → 2026-12-21 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bedd76f0e307` · [字段定义](../../DATASET.md)*
