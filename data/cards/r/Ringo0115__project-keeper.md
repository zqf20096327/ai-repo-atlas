# Ringo0115/project-keeper

⭐ 11 · TypeScript · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Ringo0115/project-keeper) · 个人维护 · 中文 README

**为 Claude Code/Codex 等编码 agent 提供仓库内持久 Markdown 记忆与本地工作台**

keeper 把项目状态、决策与经验以可 diff、可手编的 Markdown 存进代码仓库，在新会话开始前按 token 预算注入 4 个结构化文件（DECISIONS/LESSONS/INDEX/PROJECT_STATE），并在 CLI 会话/任务边界自动整理（带备份与条目 ID 守恒回滚）。接入方式包括挂载为 MCP server、本地 Web 工作台与 Windows 桌面版（仅绑定 127.0.0.1）。提供持久任务队列、Trace 视图、内容寻址文件快照回退，以及人审的写入提案机制；外部 agent 的变更性操作只生成待审提案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库内 4 个结构化 Markdown 记忆文件，按 token 预算注入并自动整理（备份+ID 守恒）
- MCP server 暴露记忆、任务队列、验证与 worktree，外部写操作仅生成人审提案
- complete_task 验证门：验证命令失败则拒绝标记任务完成
- Trace 视图与内容寻址文件历史，支持消息分叉与代码回退

## 适用场景

- 在 Claude Code/Codex 之间切换时不丢失项目上下文
- 替代手维护 CLAUDE.md 的项目记忆管理
- 通过任务队列与验证钩子管理编码 agent 的长任务交付
- 本地可视化查看模型调用轨迹并回退代码改动

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: > **Persistent, Git-friendly Markdown memory and a local workbench for AI coding agents.**
> L11: **Projects are the primary unit, not chat sessions.** Generic coding agents start from zero every session, even tho
> L127: |**MCP Server**|`keeper mcp` exposes memory, task queue, verification, and worktrees over stdio or localhost Strea

## 星数曲线

```mermaid
xychart-beta
    title "Ringo0115/project-keeper 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10 --> 18
    line [17, 11, 11]
```

2026-12-21 17 → 2026-12-24 11（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7d3b5c572786` · [字段定义](../../DATASET.md)*
