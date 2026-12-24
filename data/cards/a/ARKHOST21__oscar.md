# ARKHOST21/oscar

⭐ 6 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ARKHOST21/oscar) · [官网](https://oscar-agent.com) · 个人维护

**单二进制本地个人 AI 代理：终端与多聊天网关，工具执行带审批门控**

Rust 编写的本地个人 AI 代理，以签名静态二进制分发，提供全屏终端聊天、一次性任务执行和 Matrix（端到端加密）/Telegram/Discord/Slack 聊天网关及 HTTP API。工具运行在沙箱（unshare+chroot）中并经三级审批门控，具备持久会话（SQLite/WAL）、长期记忆、Lua 扩展工具、MCP 客户端、插件系统、SKILL.md 技能学习循环与本地 Web dashboard。面向自托管用户；运行时无需 Python/Node/包管理器。README 声明当前为 0.1.41 早期版本，1.0 前可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 工具执行经 OS 沙箱与分级审批门控，审批记录写入审计日志
- Matrix（含端到端加密）、Telegram、Discord、Slack 多网关单进程运行，支持 systemd 安装
- Lua 沙箱工具与插件系统（声明权限、安装扫描）
- 技能学习循环与后台审查者（oscar learn / proposals）

## 适用场景

- 在终端或聊天平台上自托管一个带审批控制的个人 AI 代理
- 让代理执行代码修复、文件操作等任务，危险命令需人工确认
- 通过 cron 定时任务和 Kanban 看板委托代理处理日常事务

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local AI agent in Rust, extensible in Lua: a terminal chat, one-shot
> L6: run in a sandbox behind an approval gate, durable sessions, long-term memory,
> L100: |Providers: OpenCode Go, OpenRouter, OpenAI-compatible, Anthropic|registry + per-model routing tested against a mo

## 星数曲线

```mermaid
xychart-beta
    title "ARKHOST21/oscar 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-04 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3a7e7b7b8288` · [字段定义](../../DATASET.md)*
