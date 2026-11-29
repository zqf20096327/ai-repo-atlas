# thefalconry/talon

⭐ 75 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/thefalconry/talon) · [官网](https://thefalconry.github.io) · 组织维护

**多平台 agentic AI 守护进程：接入 Telegram/Discord 等前端与可插拔后端**

以 TypeScript 源码发布的 daemon（本仓库不含 GUI 客户端），将消息前端（Telegram、WhatsApp、Discord、Teams、Terminal、Native 桥接）与可插拔 agent 后端（Claude Agent SDK、Kilo、OpenCode、Codex、Antigravity、OpenAI Agents、Kimi）组合运行，前端与后端实现统一能力接口、可同时运行多个。通过 MCP 提供消息、媒体、文件系统、cron 等工具访问，支持热重载插件、SKILL.md 技能、持久后台代理（Heartbeat/Dream）、多日目标（Goals）与虚拟文件系统视图。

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

- 多前端可同时运行，每个 chat id 由所属前端应答
- 后端可插拔，统一 Backend 能力接口，按进程选择
- 持久后台代理：Heartbeat 定时推进目标并主动发消息，Dream 做记忆整理
- 插件（npm/git/本地）与技能（含 Anthropic skills 生态）可安装启用

## 适用场景

- 在 Telegram/Discord/WhatsApp 等聊天平台运行自己的 agent
- 让 agent 承接多日目标并定时推进、主动汇报
- 自托管一个可接多种 CLI 后端的 agent 服务器

## 场景标签

`Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L13: Multi-platform agentic AI harness. Runs on **Telegram**, **WhatsApp**, **Discord**, **Microsoft Teams**, the **Term
> L97: **Dependency rule:** `core/` imports nothing from `frontend/` or `backend/`. Frontends and backends depend on core 
> L22: |**Pluggable backend**|Claude Agent SDK, Kilo, OpenCode, Codex, Antigravity, OpenAI Agents — selectable per-process

## 星数曲线

```mermaid
xychart-beta
    title "thefalconry/talon 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 68 --> 78
    line [74, 75, 76, 77, 74, 70, 69, 71, 70, 72, 75, 74, 75, 75]
```

2026-10-27 74 → 2026-11-29 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `91a2768424e4` · [字段定义](../../DATASET.md)*
