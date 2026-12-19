# mmhorda/eclipse

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/mmhorda/eclipse) · 个人维护

**自托管的个人 AI agent：Rust 单二进制，TUI+面板+网关**

运行在本机的个人 AI agent，单 Rust 二进制包含全屏 TUI、loopback 面板与对外网关，可对接任意 OpenAI-compatible 端点（本地或付费服务）。会话、记忆、技能、插件与工作区集中于 ~/.eclipse 单目录，无账号、无遥测。提供基于 deny 光标默认与 smart 辅助模型的工具审批、bubblewrap 沙箱 shell、SQLite 会话全文检索与上下文压缩、三层记忆、MCP/插件扩展、SKILL.md 技能、子 agent 委派与 cron 定时任务。状态为 beta，仅构建与测试 Linux x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制三前端：REPL、全屏 TUI、带自有终端的 loopback 面板
- 工具审批（allow once/session/deny）与 bubblewrap 沙箱 shell
- SQLite 会话全文检索、上下文压缩与三层记忆
- 插件/MCP 扩展、SKILL.md 技能、delegate/flares/cron 多 agent

## 适用场景

- 在本机跑一个无账号无遥测的个人 AI 助手
- 通过网关让其他工具以 /v1/chat/completions 驱动同一 agent
- 为 agent 的 shell 与文件编辑配置审批与沙箱隔离
- 在 Telegram 中以 bot 身份接入会话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **A personal AI agent that runs on your machine and answers to you.** One Rust binary — a
> L6: full-screen terminal interface, a loopback dashboard, and a gateway that keeps both up. It talks to
> L26: - **Three front ends over one command table.** A line-based REPL, a full-screen TUI, and the
> L56:  The gateway serves `POST /v1/chat/completions` back out, so other tools can drive the same agent.

## 星数曲线

```mermaid
xychart-beta
    title "mmhorda/eclipse 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-13 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a4ae3442eef2` · [字段定义](../../DATASET.md)*
