# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**在本地常驻运行的 Claude Code agent 插件**

hermitd 是 Claude Code 的插件（版本 1.4.51，MIT 许可），在你自己的机器上运行常驻 agent，供个人或团队使用。机制包括：多项目会话编排、跨重启的任务/监视/待决状态持久化、通过 Discord/Telegram/iMessage/自定义频道收发任务、heartbeat 与 routines 执行定期工作、自带 agent-browser 并支持接管/交还。运行依赖 Claude 订阅，提供本机、Docker 两种部署路径，Docker 需 Docker Compose v2，本机路径需 tmux。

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

- 以插件形式直接运行于 Claude Code 内，复用其订阅、工具与 MCP
- 多项目会话编排，任务与状态跨重启保留
- 接入 Discord/Telegram/iMessage/自定义频道收发任务
- heartbeat/routines/watch 实现主动式定期工作，Monitor 与 precheck 可跳过消耗 token 的运行

## 适用场景

- 让 agent 在本机维护长期任务并在需要时通过聊天提醒我
- 通过聊天频道给 agent 派活并接收进度更新
- 在团队聊天中以 @提及 方式调用 agent 处理例程

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L2:  Claude Code Plugin
> L22: **It's Claude Code.** hermitd is a plugin for Claude Code, no new harness, no wrapper around Claude Code. You get a
> L30: |Hermes Agent, OpenClaw|hermitd runs directly inside Claude Code as a plugin, without a wrapper or separate agent l

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-07"]
    y-axis "stars" 81 --> 89
    line [82, 84, 85, 86, 87, 88, 88]
```

2026-11-07 82 → 2026-12-07 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `558b9fb86e11` · [字段定义](../../DATASET.md)*
