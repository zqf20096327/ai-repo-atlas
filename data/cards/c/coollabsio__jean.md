# coollabsio/jean

⭐ 1,493 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/coollabsio/jean) · [官网](https://jean.build) · 个人维护

**AI agent 的开发环境：多 CLI 并行各占 git worktree**

Jean 将多个 agent CLI（Claude Code、Codex、Cursor、OpenCode 等）整合进统一工作区：每个任务分配独立 git worktree，agent 可并行运行，git 操作、代码评审、终端与 GitHub/Linear/Sentry 集成在同一流程内完成。它复用用户已安装的 CLI 与订阅，在用户自控的机器上运行。提供 macOS/Windows/Linux 桌面应用、无头 Linux 服务器模式、浏览器/手机 Web 访问与 iOS 应用；Linux 需 WebKitGTK 4.1，Windows 需 WebView2 Runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个 AI agent 并行运行，各占独立 git worktree
- Magic commands：代码评审、commit 信息、PR、冲突解决、issue 调查
- 桌面应用 + 无头 Linux 服务器 + 浏览器/手机 Web 访问 + iOS 应用
- GitHub、Linear、Sentry、CodeRabbit 集成

## 适用场景

- 同时开多个 agent 会话并行处理不同任务
- 从一个 GitHub issue/PR 或 Linear/Sentry 条目发起 agent 会话
- 在自有 Linux 服务器上跑 agent，从手机或浏览器远程访问

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A dev environment for AI agents. Run Claude, Codex, Cursor, OpenCode, Pi, Command Code, Grok, Kimi Code, and more in
> L11: Jean is an opinionated AI agent workspace: every task gets its own git worktree, agents run in parallel, and git, r
> L33: - Run many AI agents in parallel, each in its own git worktree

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a64735d968a6` · [字段定义](../../DATASET.md)*
