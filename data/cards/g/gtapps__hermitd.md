# gtapps/hermitd

⭐ 88 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**在本地机器常驻运行 Claude Code agent 的插件**

hermitd 是一个 Claude Code 插件，让用户在自己机器上运行常驻 agent，服务个人或团队。机制上不新增 wrapper，直接运行于 Claude Code 内；提供跨项目会话编排、跨重启的任务/监视/待决策状态持久化、心跳例行任务、Discord/Telegram/iMessage 聊天通道接入、内置 agent 浏览器、看门狗会话恢复与用量预算上限。需要已有 Claude 订阅，依赖 Claude Code 2.1.330+ 与 Bun，本地运行需 tmux。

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

- 多项目会话编排，任务与决策状态跨重启保留
- 心跳、例行任务与 watches 让 agent 在无请求间隙主动跟进
- 接入 Discord、Telegram、iMessage 或自定义聊天通道
- 每日/每周/每月用量预算，静默检查不消耗模型 token

## 适用场景

- 给 agent 分派持续职责：维护调研、监控系统、跑例行任务
- 在团队聊天里 @ agent 分派工作并接收结果
- 让 agent 在 Docker 中自托管运行，通过聊天远程交互

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Run an **always-on Claude Code agent** on your own machine, for **you** or **your team**.
> L22: **It's Claude Code.** hermitd is a plugin for Claude Code, no new harness, no wrapper around Claude Code. You get a

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05"]
    y-axis "stars" 81 --> 89
    line [83, 82, 84, 85, 86, 87, 88, 88]
```

2026-11-02 83 → 2026-12-05 88（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `373ab5610dd7` · [字段定义](../../DATASET.md)*
