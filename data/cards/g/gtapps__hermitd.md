# gtapps/hermitd

⭐ 87 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**自托管的常驻 Claude Code 智能体插件，个人或团队可用**

hermitd 是一个 Claude Code 插件：在本机以常驻方式运行 Claude Code 智能体，支持多项目会话编排、跨重启的任务与决策持久化、外部 watchdog 会话恢复，以及基于心跳的主动任务检查与定时 routines。可通过 Discord、Telegram、iMessage 或自定义渠道收发任务，自带 agent-browser 浏览器并可与用户交接。运行依赖用户的 Claude 订阅，需 Claude Code 2.1.330+、Bun 1.4.2+ 与 tmux，也提供 Docker Compose v2 部署路径，配置项涵盖预算上限、审批策略与上下文管理等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 常驻智能体：心跳检查职责、routines 定时任务、watches 监视变更，跨会话续接进度
- 多项目编排与会话持久化，watchdog 自动恢复失败会话
- 接入 Discord/Telegram/iMessage/自定义渠道，任务可携请求人、截止日期与结果确认的任务记录
- 配置含审批策略、预算上限、上下文清理与审计台账

## 适用场景

- 在自己或团队的机器上常驻运行 Claude Code 智能体处理例行工作
- 通过聊天软件给智能体派活并接收进度更新与决策请求
- 让智能体持续维护研究资料、监视系统并跟进未完成事项

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L10: Run an **always-on Claude Code agent** on your own machine, for **you** or **your team**.
> L22: **It's Claude Code.** hermitd is a plugin for Claude Code, no new harness, no wrapper around Claude Code. You get a

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-28", "2026-11-29"]
    y-axis "stars" 81 --> 88
    line [82, 83, 82, 84, 85, 86, 87]
```

2026-10-27 82 → 2026-11-29 87（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3f2b27b2926e` · [字段定义](../../DATASET.md)*
