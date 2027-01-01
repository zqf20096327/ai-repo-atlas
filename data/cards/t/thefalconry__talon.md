# thefalconry/talon

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/thefalconry/talon) · [官网](https://thefalconry.github.io) · 个人维护

**自托管多平台 agent 守护进程：接入 Telegram/Discord/Teams/终端**

一个自托管的 agentic AI 守护进程（仅服务端，不含 GUI），通过可插拔前端运行在 Telegram、WhatsApp、Discord、Teams、终端及 Native bridge 客户端上，后端可在 Claude Agent SDK、Kilo、OpenCode、Codex、Antigravity、Kimi、OpenAI Agents 间按进程选择，统一实现同一 Backend 能力接口。通过 MCP 提供消息、媒体、文件系统、cron、触发器等工具访问；支持热重载插件、SKILL.md 技能、持久后台代理（Heartbeat/Dream/Goals）、任务表与事件总线。要求 Bun 1.3+ 或 Node.js 24+，提供独立二进制。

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

- 多前端并行运行（Telegram/WhatsApp/Discord/Teams/终端/Native bridge），按 chat id 路由
- 可插拔后端统一实现同一 Backend 能力接口，支持流式输出、模型回退与上下文溢出恢复
- 持久后台代理：Heartbeat（默认每小时推进 Goals）与 Dream（记忆整理）
- MCP 工具访问与热重载插件系统（npm/git/本地源安装）

## 适用场景

- 在 Telegram/Discord 等聊天平台运行自己的持久 agent
- 为同一个 agent 配置多个可切换的模型后端
- 给 agent 设定跨多天的持续目标并让其主动汇报进展

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Multi-platform agentic AI harness. Runs on **Telegram**, **WhatsApp**, **Discord**, **Microsoft Teams**, the **Term
> L97: **Dependency rule:** `core/` imports nothing from `frontend/` or `backend/`. Frontends and backends depend on core 
> L22: |**Pluggable backend**|Claude Agent SDK, Kilo, OpenCode, Codex, Antigravity, OpenAI Agents — selectable per-process

## 星数曲线

```mermaid
xychart-beta
    title "thefalconry/talon 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-21", "2026-12-22", "2027-01-01"]
    y-axis "stars" 74 --> 80
    line [75, 77, 78, 79, 79]
```

2026-12-03 75 → 2027-01-01 79（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7fb4c5ac1348` · [字段定义](../../DATASET.md)*
