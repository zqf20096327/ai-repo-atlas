# gtapps/hermitd

⭐ 91 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管的常驻 Claude Code Agent 插件，多渠道接入**

以 Claude Code 插件形式运行的常驻 agent，部署在用户自己的机器上并使用其 Claude 订阅或 API key。通过 heartbeat、routines、watches 提供主动式定时工作，可接入 Discord、Telegram、iMessage 等 chat 渠道分配和接收任务，内置 managed browser、会话持久化与外部 watchdog 恢复。可自定义 prompt、skills、hooks、MCP servers 等，并通过插件导入机制复用 OpenClaw/Hermes 的技能包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 常驻 agent：heartbeat 检查职责、routines 定时执行、watches 监控变更
- 多渠道接入：Discord、Telegram、iMessage 及 OpenClaw 支持的平台（经 hermitd-relay）
- 自带 managed browser，重复查询可保存为可重放的 flows
- 复用 OpenClaw/Hermes 的 skills 与工具插件，经 MCP 服务接入

## 适用场景

- 在团队 chat 渠道中给 agent 分派任务并接收结果
- 定时巡检 CI 报错、供应商门户发票等重复性工作
- 让 agent 操作本地数据库、SSH、局域网设备等资源

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: # Always-on Claude Code agent, local, fully customizable.
> L10: Run it on your own machine and your **Claude subscription**, for **you** or **your team**.
> L14: **Multi-user, channel-agnostic.** Connect **Discord, Telegram, iMessage, any compatible Claude Code channel**, or a

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 84 --> 92
    line [85, 86, 87, 88, 89, 91, 91]
```

2026-11-24 85 → 2026-12-23 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f8050cac9e2c` · [字段定义](../../DATASET.md)*
