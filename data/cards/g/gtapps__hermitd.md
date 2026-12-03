# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**常驻本机的 Claude Code 常驻 agent 插件**

作为 Claude Code 插件安装，在用户自己的机器或服务器上运行一个持续在线的编码 agent：通过心跳检查持续职责、例程执行定时任务、watch 感知变化，任务与待决事项跨重启保留。支持经 Discord、Telegram、iMessage 或自定义频道派发与接收工作，agent 自带浏览器可随时接管。运行在用户的 Claude 订阅上而非 API 计费，可用 MCP 服务器、技能与插件扩展，提供仪表盘、用量上限与审计式设置管理。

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

- 心跳/例程/watch 机制支持无需每次请求的主动式工作
- 通过 Discord/Telegram/iMessage 等聊天频道派发与回收任务
- 持久会话状态与外部 watchdog 跨重启恢复
- Monitor 与预检可在模型外运行以跳过无谓的 token 消耗

## 适用场景

- 给自己或团队维护一个常驻后台的编码 agent
- 在聊天软件里给 agent 派活并接收进度更新
- 定时执行系统监控与研究整理等例行任务
- 在无人值守场景下通过预算上限与审批策略控制 agent 行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Run an **always-on Claude Code agent** on your own machine, for **you** or **your team**.
> L22: **It's Claude Code.** hermitd is a plugin for Claude Code, no new harness, no wrapper around Claude Code. You get a

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 81 --> 89
    line [82, 83, 82, 84, 85, 86, 87, 88, 88]
```

2026-10-31 82 → 2026-12-03 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2514fab832eb` · [字段定义](../../DATASET.md)*
