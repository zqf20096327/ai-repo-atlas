# coollabsio/jean

⭐ 1,494 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/coollabsio/jean) · [官网](https://jean.build) · 个人维护

**给 AI agent 提供并行开发环境：git worktree 隔离多任务**

Jean 是一个面向 AI agent 的开发环境：为每个任务分配独立的 git worktree，使多个 agent CLI（Claude、Codex、Cursor、OpenCode 等）在用户自有机器上并行运行，并将 git、代码评审、终端与 GitHub/Linear/Sentry 集成整合进同一工作流。它复用用户已安装的 agent CLI 与订阅，提供桌面应用（macOS/Windows/Linux）、Linux 无头服务器、Docker 镜像、iOS 应用与浏览器/手机 Web 访问；远程访问建议配合 Tailscale，不暴露公网。核心维护者为个人。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务一个 git worktree，多个 agent CLI 并行运行
- 集成 GitHub、Linear、Sentry、CodeRabbit，含 diff 行内评论评审
- 桌面应用 + 无头 Linux 服务器 + Docker 镜像 + iOS 应用多种形态
- Magic commands：代码评审、提交信息、PR、冲突解决

## 适用场景

- 同时让多个 AI agent 在不同 worktree 里并行处理多个任务
- 在 Linux 服务器上跑无头 agent 环境，从手机或浏览器接入
- 从 GitHub issue 或 PR 直接启动 agent 会话并跟踪评审

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A dev environment for AI agents. Run Claude, Codex, Cursor, OpenCode, Pi, Command Code, Grok, Kimi Code, and more in
> L11: Jean is an opinionated AI agent workspace: every task gets its own git worktree, agents run in parallel, and git, r

## 星数曲线

```mermaid
xychart-beta
    title "coollabsio/jean 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1424 --> 1499
    line [1430, 1432, 1433, 1435, 1437, 1439, 1444, 1446, 1451, 1452, 1454, 1457, 1459, 1465, 1468, 1469, 1475, 1477, 1478, 1486, 1490, 1491, 1492, 1493, 1493]
```

2026-11-25 1,430 → 2026-12-24 1,493（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2157fbc1e60d` · [字段定义](../../DATASET.md)*
