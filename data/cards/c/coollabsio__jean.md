# coollabsio/jean

⭐ 1,468 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/coollabsio/jean) · [官网](https://jean.build) · 个人维护

**AI 编码 agent 的并行开发工作区：每个任务一个 git worktree**

Jean 为 AI 编码 agent 提供统一的开发工作区：每个任务自动创建独立 git worktree，多个 agent 会话并行运行，并集成 GitHub/Linear/Sentry、多终端、diff 审阅与命令面板等开发工具。支持 Claude、Codex、Cursor 等 10 种 agent CLI 后端，可按模式指定模型与推理档位。以桌面应用（macOS/Windows/Linux）或无头 jean-server 形式运行，所有实例可提供基于 token 认证的浏览器访问；依赖用户已有的 CLI 安装与订阅，无供应商锁定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每任务一个 git worktree，agent 并行会话运行
- 接入 10 种 agent CLI 后端，支持 MCP、多 agent 协作与模型选择
- GitHub Issues/PRs/安全告警、Linear、Sentry 集成，可从 issue 起始会话
- 桌面应用与无头 jean-server 均可经 HTTP/WebSocket 提供 token 认证的 Web UI

## 适用场景

- 在同一项目里并行运行多个 AI 编码会话而互不冲突
- 从 GitHub issue 或 Linear 任务一键发起 agent 会话
- 在远程 Linux 服务器上跑 agent，用浏览器或手机访问会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A dev environment for AI agents. Run Claude, Codex, Cursor, OpenCode, Pi, Command Code, Grok, Kimi Code, Antigravity
> L11: Jean is an opinionated AI agent workspace. It has strong opinions about how AI-assisted development should work: ev
> L39: - **AI Backends** - Claude, Codex, Cursor, OpenCode, Pi, Command Code, Grok, Kimi Code, Antigravity (beta), and Mus

## 星数曲线

```mermaid
xychart-beta
    title "coollabsio/jean 星数(近 23 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1412 --> 1473
    line [1417, 1421, 1422, 1424, 1426, 1430, 1431, 1429, 1430, 1432, 1433, 1435, 1437, 1439, 1444, 1446, 1451, 1452, 1454, 1457, 1459, 1465, 1468]
```

2026-11-13 1,417 → 2026-12-12 1,468（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9badfccfc629` · [字段定义](../../DATASET.md)*
