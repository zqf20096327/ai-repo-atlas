# AliceLJY/telegram-ai-bridge

⭐ 20 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AliceLJY/telegram-ai-bridge) · 个人维护 · 中文 README

**让多个 AI 编码代理在 Telegram 群组中协作自托管桥接器**

以 Telegram 为终端的代理编排桥接器：将 Claude Code、Codex、Antigravity CLI（agy）、Kimi Code 四个后端 CLI/SDK 封装为独立 Telegram bot，通过自研 A2A-TG 信封协议（基于 generation 计数的环路抑制与聊天级幂等）协调多代理通信。支持 N 个并行 Claude 会话共享记忆层（CLAUDE.md/MCP/SQLite），提供 @mention 分发、Discuss 模式、会话管理命令、双向媒体回传、发送重试与限流等可靠性机制。面向希望在手机上远程控制与协同多个编码代理的开发者，需 Bun 运行时与至少一个后端 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- A2A-TG 信封协议：generation 计数环路抑制 + 5 层环路防护
- 多实例并行会话共享记忆（SQLite 默认，Redis 可选）
- 会话全生命周期手机端操作（/new /resume /peek /model /cancel）
- 双向媒体：截图/文件自动回传聊天，长代码转附件

## 适用场景

- 在手机上远程控制桌面端运行的 Claude Code 会话
- 让 Claude 与 Codex 在群里互相评审代码并自动限环
- 多 bot 战争室模式并行分派编码任务
- 将 A2A-TG 协议嵌入自己的 Telegram bot

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: *Claude Code, Codex, Agy, and Kimi as independent full-stack bots, coordinated over a Telegram-native envelope proto
> L41: |**Let Claude and Codex actively talk to each other in a group**|A2A-TG: Heterogeneous agents in one group chat|A2A
> L123: **Prerequisites:** Bun runtime, a Telegram bot token (from @BotFather), and at least one backend CLI: Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "AliceLJY/telegram-ai-bridge 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-19", "2026-12-26", "2026-12-28"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-29 17 → 2026-12-28 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `390d25963a88` · [字段定义](../../DATASET.md)*
