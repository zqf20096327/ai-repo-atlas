# gtapps/hermitd

⭐ 94 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**本地自托管的常驻 Claude Code Agent 插件**

以 Claude Code 插件形式安装的常驻 Agent：运行在用户自己的机器与 Claude 订阅上，支持通过 Discord、Telegram、iMessage 等聊天渠道派发任务并接收结果。可自定义提示词、容器、技能、hooks、MCP 服务器与 mods，并提供心跳例程、定时任务、页面监视、内置 agent-browser、持久化知识库（raw/ → compiled/ wiki）、会话恢复 watchdog、评测与用量控制等机制。支持 Linux/macOS/WSL2，可经 Docker Compose 部署，需 Claude Code 2.1.354+ 与 Bun 1.5.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Claude Code 插件运行，无需新增 wrapper 或独立 agent loop，可复用原生插件、Artifacts 与 evals
- 多用户、多渠道接入（Discord/Telegram/iMessage/兼容渠道），支持逐人/逐聊天权限与审批策略
- 心跳、例程、监视与 Monitor 预检可在模型外运行以节省 token
- 支持导入 OpenClaw/Hermes 等其他 Agent 的技能、插件与聊天平台配置

## 适用场景

- 为个人或团队搭建一个常驻本地、通过聊天软件派任务的 Claude Agent
- 让 Agent 定时巡检网页、跑例行任务并在有变化时主动通知
- 在团队群聊中让成员各自认领和跟踪任务，并按聊天配置权限

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L4:  Claude Code Plugin
> L10: # Always-on Claude Code agent, local, fully customizable.
> L14: Make it yours: change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build your o

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 86 --> 95
    line [87, 88, 89, 91, 92, 93, 94]
```

2026-12-01 87 → 2026-12-30 94（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `07d7e7404019` · [字段定义](../../DATASET.md)*
