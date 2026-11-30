# coollabsio/jean

⭐ 1,439 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/coollabsio/jean) · [官网](https://jean.build) · 个人维护

**为 AI 编码 agent 提供统一开发环境的工作台**

Jean 是一个面向 AI agent 的工作空间：每项任务自动创建独立 git worktree，多个 agent 后端（Claude、Codex、Cursor、OpenCode、Grok、Kimi Code 等）并行运行，并集成 git 操作、diff 审查、终端、GitHub/Linear/Sentry 于同一界面。可作为桌面应用（Tauri 构建）或 Linux 无头服务器 jean-server 运行，后者支持 SSH 安装、systemd 服务与浏览器 Web 访问（token 认证）。使用用户自有的 CLI 安装与订阅，运行在用户自控的机器上。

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

- 每个任务独立 git worktree，多 agent 并行运行
- 支持 10 种 agent 后端，含模型选择、MCP、多 agent 协作
- GitHub/Linear/Sentry 集成，可从 issue/PR 启动会话
- 桌面应用与无头服务器双形态，浏览器远程访问

## 适用场景

- 并行管理多个 AI 编码任务且互不污染代码
- 从 GitHub issue 自动创建 worktree 并起草执行计划
- 在远程 Linux 服务器上跑 agent，用浏览器或手机访问

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Jean is an opinionated AI agent workspace. It has strong opinions about how AI-assisted development should work: eve
> L37: - **AI Backends** - Claude, Codex, Cursor, OpenCode, Pi, Command Code, Grok, Kimi Code, Antigravity (beta), and Mus

## 星数曲线

```mermaid
xychart-beta
    title "coollabsio/jean 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1350 --> 1447
    line [1369, 1375, 1379, 1382, 1384, 1386, 1358, 1401, 1408, 1411, 1412, 1417, 1421, 1422, 1424, 1426, 1430, 1431, 1429, 1430, 1432, 1433, 1435, 1437, 1439]
```

2026-10-28 1,369 → 2026-11-30 1,439（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0d2f2dba12f9` · [字段定义](../../DATASET.md)*
