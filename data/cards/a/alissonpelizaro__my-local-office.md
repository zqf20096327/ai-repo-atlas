# alissonpelizaro/my-local-office

⭐ 3 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/alissonpelizaro/my-local-office) · 个人维护

**为 Claude Code agent 提供本地等距办公室 UI 的编排工具**

在本地运行的虚拟办公环境：每个仓库对应一个 AI 员工，按部门分组，员工之间可通过内置 MCP 互相查询、委托任务，外部或破坏性操作需用户在 UI 卡片中批准。每个任务是在对应仓库中的一次 claude -p 运行，沿用现有 CLAUDE.md 与技能配置。数据存于本地 Node 服务器与 SQLite 文件，支持订阅或任意 Anthropic/OpenAI 兼容 provider。需预装并登录 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个仓库一个 AI 员工，任务为真实 claude -p 运行，保留 CLAUDE.md 与 allowlists
- 内置 MCP 服务器支持跨仓库查找同事、咨询与任务委托
- 权限卡片机制：push/PR/删除等操作等待用户一键批准
- 支持 git worktree 隔离、定时任务、费用统计与远程访问 token

## 适用场景

- 同时管理多个仓库的 Claude Code agent 会话
- 让 agent 跨仓库互相咨询 API 用法并委托任务
- 对 push、PR、删除等敏感操作集中审批

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L23: - **One employee per repo.** Each task is a real `claude -p` run in that repo, so your `CLAUDE.md`, skills and allo
> L114: Each task spawns `claude -p` with stream-json in the employee's repo (or worktree). The `office` MCP server gives 

## 星数曲线

```mermaid
xychart-beta
    title "alissonpelizaro/my-local-office 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `54e5284b357c` · [字段定义](../../DATASET.md)*
