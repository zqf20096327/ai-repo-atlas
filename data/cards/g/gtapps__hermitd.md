# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**常驻本地、可定制的 Claude Code 插件化 Agent**

hermitd 是一个 Claude Code 插件，将 Claude Code Agent 变为常驻运行的服务：支持多项目会话编排、心跳例行任务、持久监视与重启后恢复，任务状态跨会话保留。通过 Discord、Telegram、iMessage 或自定义渠道交互，自带 agent-browser 浏览器并可接管。运行在用户自己的 Claude 订阅或 API key 上，支持自定义提示词、技能、插件、hooks 与 MCP 服务器，通过 tmux 本机运行或 Docker Compose 部署。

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

- 以 Claude Code 插件形式运行，不新增包装层
- 心跳、例行任务与监视器支持主动跟进未完成工作
- 连接 Discord/Telegram/iMessage/自定义渠道，支持 Remote Control 接管会话
- 自带 agent-browser 浏览器，支持 Take over/Hand back

## 适用场景

- 让 Agent 长期维护研究、监控系统并跟进未完成任务
- 通过聊天渠道给团队 Agent 分派任务并接收进度
- 本地网络内操作数据库、SSH、LAN 设备等资源

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L8: # Always-on Claude Code agent, local, fully customizable.
> L22: **It's Claude Code.** hermitd is a plugin for Claude Code, no new harness, no wrapper around Claude Code. You get a
> L38: **Choose one installation method below.** Run it from the folder where you want your agent, empty or existing. Runs

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-10"]
    y-axis "stars" 83 --> 89
    line [84, 85, 86, 87, 88, 88]
```

2026-11-11 84 → 2026-12-10 88（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1b8dae562501` · [字段定义](../../DATASET.md)*
