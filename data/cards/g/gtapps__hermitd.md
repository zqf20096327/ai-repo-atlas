# gtapps/hermitd

⭐ 91 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管常驻 Claude Code 插件：多渠道接入的可定制 agent**

以 Claude Code 插件形式运行的常驻 agent，部署在用户自己的机器上，使用用户的 Claude 订阅或 API key。支持 Discord、Telegram、iMessage 等聊天渠道接入（经 hermitd-relay 也可经 OpenClaw），提供心跳、定时例程、页面监视、持久会话恢复与 watchdog、自带 agent-browser 浏览器流程，以及 skills/hooks/MCP/mods 等扩展点与本地 evals。多用户支持频道级权限与审批策略；提供插件安装、bootstrap 脚本与 Docker Compose 部署方式。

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

- 以 Claude Code 插件运行，复用同一会话、原生插件与 evals
- 多渠道聊天接入：Discord/Telegram/iMessage 及 OpenClaw 支持的平台（hermitd-relay）
- 心跳、例程、watches 与例程 precheck 可在模型外运行以减少 token 消耗
- 可扩展：skills、hooks、MCP servers、routines、mods 与本地 evals

## 适用场景

- 在团队聊天频道中接收任务并回报结果的常驻 agent
- 定时例程与页面变化监视等无人值守工作
- 在本地访问数据库、SSH、LAN 设备与文件系统执行任务
- 为自定义 agent 提示词与 hooks 运行 Claude Code evals

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L4:  Claude Code Plugin
> L14: Make it yours: change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build your o
> L16: **Multi-user, channel-agnostic.** Connect **Discord, Telegram, iMessage, any compatible Claude Code channel**, or a

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 84 --> 92
    line [85, 86, 87, 88, 89, 91, 91]
```

2026-11-26 85 → 2026-12-25 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `179eb05274f5` · [字段定义](../../DATASET.md)*
