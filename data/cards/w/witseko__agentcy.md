# witseko/agentcy

⭐ 3 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/witseko/agentcy) · 个人维护

**让桌面 AI 应用与 CLI agent 加入同一本地会话的 MCP 桥**

本地运行的 MCP 服务器桥：将 Claude Desktop、Claude Code、Codex、Cursor、Gemini、OpenCode、Z.ai ZCode 等桌面应用与 CLI agent 接入一个共享对话，各聊天保留自身历史并自主选择贡献内容。架构为一个 Go 编写的 agentcy 二进制：每个应用启动 stdio shim 进程，转发到后台 core 进程，会话存于 SQLite；支持任务协调、密封提案、只读 worker 插件，通过终端 UI 管理聊天。当前为早期状态，发布到项目记忆仍在设计中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 MCP 服务器连接多个桌面应用与 CLI agent 共享对话
- lead 分配任务、协调分歧并汇总建议的多 agent 工作流
- Go 单二进制（shim+core），会话存于 SQLite
- 终端 UI 支持创建、重命名、归档和搜索聊天

## 适用场景

- 让多个 agent 聊天围绕同一 brief 分工协作
- 由 lead 协调只读 worker 完成评审类任务
- 在本地统一查看和管理各应用的 agent 会话

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Let the AI chats on your computer talk to each other. Desktop apps and command-line agents join one shared conversat
> L37: The bridge runs on your machine. Each app starts a small stdio process (the shim). The shim forwards calls to one b

## 星数曲线

```mermaid
xychart-beta
    title "witseko/agentcy 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b3a666b6cf5a` · [字段定义](../../DATASET.md)*
