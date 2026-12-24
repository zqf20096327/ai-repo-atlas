# danilokhury/Synabun

⭐ 77 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/danilokhury/Synabun) · [官网](https://synabun.ai) · 个人维护

**给编码 Agent 的本地 Agent 编排层：持久记忆+多 Worker 调度**

SynaBun 是一个自托管的 AI 编码 Agent 编排层（ADE），围绕 Claude Code、Codex、OpenCode、Antigravity 等已有 CLI Agent 运行：一个 Assistant 规划并通过路由卡把任务分派给并行受监督的 Worker，团队任务在隔离的 git worktree 中执行并经测试通过后合入。内置基于 MCP 的持久记忆服务器（本地 SQLite + Transformers.js 本地嵌入），附带浏览器自动化、computer use、循环调度、技能库与 3D 记忆地图。npm 全局安装，需 Node.js 22.5+，无云账户、无 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 MCP 的持久记忆服务器，本地 SQLite 存储与本地嵌入（all-MiniLM-L6-v2）
- Assistant 规划路由，任务分派给 Claude Code/Codex/OpenCode/Antigravity 并行 Worker
- 团队任务在隔离 git worktree 执行，测试通过后才合入
- 浏览器/computer use/循环调度/技能库与 3D 记忆地图

## 适用场景

- 在同一工作区统一管理多个编码 CLI Agent 并行干活
- 让编码 Agent 跨会话记住项目决策与上下文
- 把一个大任务拆给多个 Agent 在独立分支协作后合并

## 场景标签

`Agent 记忆` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6:  SynaBun is a free, local-first AI coding agent harness for Claude Code, Codex CLI, OpenCode and Antigravity, with p
> L30: SynaBun is an **agent harness**: the layer that sits around your coding agents so they can do real work together, s
> L45: |**What it is**|An agent harness (Agent Development Environment) for AI coding agents, with a built-in MCP memory s

## 星数曲线

```mermaid
xychart-beta
    title "danilokhury/Synabun 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-05", "2026-12-07", "2026-12-22", "2026-12-24"]
    y-axis "stars" 74 --> 79
    line [75, 76, 77, 78, 77, 77]
```

2026-11-25 75 → 2026-12-24 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `69c2b28329fe` · [字段定义](../../DATASET.md)*
