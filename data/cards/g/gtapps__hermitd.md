# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**在本地机器上常驻运行的 Claude Code 智能体插件**

以 Claude Code 插件形式发布，无需新外壳或独立 agent 循环，直接在 Claude Code 内运行常驻智能体。提供多项目会话编排、跨重启的持久任务状态、外部 watchdog 会话恢复、心跳例行任务、Discord/Telegram/iMessage 等聊天通道接入、自带 agent-browser、以及 raw/ 到 compiled/ 的知识库维护。运行依赖用户的 Claude 订阅，需 Claude Code 2.1.337+ 与 Bun 1.4.2+，支持 Linux/macOS/WSL2，可经 Docker Compose 部署。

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

- 多项目编排与会话接续：可在 Claude 应用或 CLI 中接管同一会话
- 心跳与例行任务在模型外执行预检，跳过时不消耗模型 token
- 接入 Discord、Telegram、iMessage 或自定义通道，支持语音消息转写回复
- 配置写入记录于脱敏审计账本，支持用量预算上限与暂停

## 适用场景

- 让智能体长期承担监控、例行任务和未完成工作的跟进
- 通过聊天软件给团队内的智能体派活并接收进度
- 本地无人值守运行需要会话恢复与看护的 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Run an **always-on Claude Code agent** on your own machine, for **you** or **your team**.
> L22: **It's Claude Code.** hermitd is a plugin for Claude Code, no new harness, no wrapper around Claude Code. You get a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d8514a88bf0a` · [字段定义](../../DATASET.md)*
