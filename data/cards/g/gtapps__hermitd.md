# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管的常驻 Claude Code Agent 插件，可自定义**

以 Claude Code 插件形式运行的常驻 agent：在本地机器或 Docker 中运行，使用用户的 Claude 订阅或 API key，支持通过 Discord、Telegram、iMessage 等聊天渠道分配任务并接收结果。提供心跳检查、定时例程、页面监视、持久会话状态与外部 watchdog 恢复、自带托管浏览器、权限与审批策略、用量上限与暂停控制，并可添加 skills、hooks、MCP servers 等扩展及运行自定义 evals。运行于 Linux、macOS 或 WSL2。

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

- 以 Claude Code 插件运行，无需新封装，可继续原会话
- 心跳、定时例程与页面监视实现主动式任务跟进
- 多用户聊天渠道接入，支持按渠道的权限与审批策略
- 可复用 OpenClaw/Hermes 的 skills 与工具插件（经 MCP）

## 适用场景

- 在团队聊天渠道中给常驻 agent 分配开发与运维任务
- 定时例程与页面监视自动跟进重复性工作
- 在本地数据库、SSH、局域网设备所在机器上运行 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Claude Code Plugin
> L8: # Always-on Claude Code agent, local, fully customizable.
> L12: Make it yours: change its prompt and container, add skills, routines, hooks, MCP servers and mods, and build your o

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-17"]
    y-axis "stars" 84 --> 89
    line [85, 86, 87, 88, 88]
```

2026-11-18 85 → 2026-12-17 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9491e958f7af` · [字段定义](../../DATASET.md)*
