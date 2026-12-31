# generalaction/emdash

⭐ 6,425 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/generalaction/emdash) · [官网](https://emdash.com/classic) · 组织维护

**并行运行多个编码 agent 的开源桌面应用**

面向使用 AI 编码代理的开发者的桌面应用：在同一界面内并行运行多个 agent CLI，每个 agent 隔离在独立 Git worktree 与分支中，支持本地或 SSH 连接远程机器执行。可从 Linear、GitHub、Jira、GitLab 等平台将 issue 送入 agent，在应用内审查 diff、创建 PR、检查 CI 并合并。自动检测已安装的 provider CLI，本地优先，状态存于本地 SQLite，遥测可关闭。提供 macOS/Windows/Linux 安装包。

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

- 多个编码 agent 并行运行，各自隔离于独立 Git worktree 与分支
- 自动检测已安装的 agent CLI（Claude Code、Codex、Cursor 等）
- 从 Linear/Jira/GitHub 等 9 个平台拉取 issue 送入 agent
- SSH/SFTP 远程项目支持，凭证存于系统钥匙串

## 适用场景

- 同时跑多个编码 agent 处理不同任务而不用切换终端
- 把 Jira/Linear 工单直接派给 AI agent 处理
- 在应用内完成 diff 审查、PR 创建与合并
- 通过 SSH 在远程服务器代码库上运行并行 agent 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Emdash Classic is the open-source desktop app for running coding agents in parallel. Run Claude Code, Codex, OpenCod
> L42: The app automatically detects installed provider CLIs, including Claude Code, Codex, Cursor,

## 星数曲线

```mermaid
xychart-beta
    title "generalaction/emdash 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6314 --> 6435
    line [6324, 6335, 6337, 6345, 6352, 6358, 6369, 6370, 6371, 6372, 6371, 6375, 6378, 6382, 6383, 6385, 6386, 6387, 6394, 6400, 6405, 6406, 6409, 6411, 6423, 6425]
```

2026-12-02 6,324 → 2026-12-31 6,425（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8b7e3e7f4d6e` · [字段定义](../../DATASET.md)*
