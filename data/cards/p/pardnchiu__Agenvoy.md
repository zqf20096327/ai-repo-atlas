# pardnchiu/Agenvoy

⭐ 793 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地运行的 Go 单文件 AI Agent：自动化工作流并经 MCP 共享工具**

以单个 Go 二进制分发的本地 AI Agent：执行多步任务、按一句话创建定时任务、本地文件 RAG 问答，可自动编写并在沙箱中测试自有工具；工具库经内置 MCP server 供 Claude Code、Codex 等 MCP 客户端共用。数据存于本地 SQLite，凭据存系统钥匙串，沙箱（sandbox-exec/bwrap）默认隔离网络。支持 TUI/Web/Telegram/Discord/REST 多渠道，多模型按任务路由，提供 41 个内置工具。支持 macOS/Linux/WSL/Android 终端运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动生成并沙箱测试工具，经 MCP server 与 Claude Code/Codex 共享工具库
- 一句话创建定时任务并推送结果，Telegram/Discord 仅用出站连接
- 三层记忆：上下文窗口、向量检索、SQLite FTS 归档
- 多模型任务路由：11 个 provider + OpenAI 兼容端点

## 适用场景

- 在本地机器上让 Agent 执行研究、文件操作等多步任务
- 一句话设置每日定时报告并推送到 Telegram
- 让 Claude Code 与 Codex 复用同一套工具库
- 对本地文件做检索问答（RAG）

## 场景标签

`AI 助手` `工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Agenvoy — a local AI agent for workflow automation
> L6:  Builds and sandbox-tests its own tools, shared with Claude Code and Codex over MCP.
> L113: - **Execution, not just chat** — Live research, file work, and multi-step tasks.

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 674 --> 803
    line [695, 699, 684, 688, 693, 700, 710, 716, 724, 729, 738, 743, 754, 751, 746, 743, 744, 746, 748, 753, 759, 762, 769, 782, 787, 793]
```

2026-12-03 695 → 2027-01-01 793（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f2ed62246700` · [字段定义](../../DATASET.md)*
