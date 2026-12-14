# coollabsio/jean

⭐ 1,475 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/coollabsio/jean) · [官网](https://jean.build) · 组织维护

**为 AI 编程 agent 提供并行开发环境：worktree 隔离+集成工作流**

Jean 是一个 AI agent 工作区应用：每个任务分配独立 git worktree，支持并行运行多个 agent 会话，并整合 git 操作、diff 评审、终端、GitHub/Linear/Sentry 集成于同一界面。可作桌面应用（macOS/Windows/Linux）或 Linux 无头服务器运行，桌面端可同时管理本地与远程项目。使用用户自有的各 CLI 安装与订阅，不提供模型托管；桌面依赖系统 webview，服务器版提供 Web Access 与 token 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务独立 git worktree，多 agent 并行会话与 recap
- 支持 Claude/Codex/Cursor/OpenCode 等 10 种 AI CLI 后端，含模型选择与 MCP 支持
- GitHub/Linear/Sentry/CodeRabbit 集成，可从 issue/PR 启动会话
- 桌面应用、无头服务器（含 systemd 安装脚本与 Docker 镜像）、手机浏览器访问三种形态

## 适用场景

- 同时让多个 AI agent 在不同 worktree 并行改代码
- 从 GitHub issue 自动建 worktree 出计划并执行
- 在自有服务器上远程管理 AI 编码会话并从手机查看

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A dev environment for AI agents. Run Claude, Codex, Cursor, OpenCode, Pi, Command Code, Grok, Kimi Code, Antigravity
> L11: Jean is an opinionated AI agent workspace. It has strong opinions about how AI-assisted development should work: ev
> L39: - **AI Backends** - Claude, Codex, Cursor, OpenCode, Pi, Command Code, Grok, Kimi Code, Antigravity (beta), and Mus

## 星数曲线

```mermaid
xychart-beta
    title "coollabsio/jean 星数(近 24 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1417 --> 1473
    line [1421, 1422, 1424, 1426, 1430, 1431, 1429, 1430, 1432, 1433, 1435, 1437, 1439, 1444, 1446, 1451, 1452, 1454, 1457, 1459, 1465, 1468, 1469, 1469]
```

2026-11-15 1,421 → 2026-12-14 1,469（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e6831aa7ea87` · [字段定义](../../DATASET.md)*
