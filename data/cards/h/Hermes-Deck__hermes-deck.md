# Hermes-Deck/hermes-deck

⭐ 50 · JavaScript · 推送 2026-12-24 · [GitHub](https://github.com/Hermes-Deck/hermes-deck) · 个人维护

**管理 Hermes Agent 的桌面客户端：聊天、监控与干预**

Hermes Deck 是面向 Hermes Agent 的桌面管理应用，覆盖 Windows、macOS 与 Linux。用户可在同一窗口与多个 Hermes agent 聊天，查看其实时状态（思考、工具调用、子 agent），排队、转向、中断或接管任务，并监控 token、成本与用量限额。通过插件经 SSH、WSL 或本地连接到已运行的 Hermes 实例；可选 relay 组件提供全 agent 实时视图与主机级用量，agent 浏览器与桌面控制功能默认关闭需手动开启，另可选接入 Telegram。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Hermes profile 一个聊天与人格，会话可跨平台搜索续接
- 实时查看 agent 思考、工具与子 agent，支持队列/转向/中断/接管
- 用量面板：token、成本、缓存与 Claude/Codex 限额
- agent 浏览器与单窗口桌面控制，默认关闭、可随时叫停

## 适用场景

- 在一台电脑上集中管理多台主机上运行的 Hermes agent
- 审批 agent 的风险命令并观察其桌面操作
- 跟踪各 agent 的 token 用量与订阅限额

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: Hermes Deck is a desktop app for Hermes Agent. It lets you chat with
> L7: eye on usage and subscription limits, all from one window on your Windows, macOS or Linux computer. It connects to t
> L8: Hermes instance you already run, over SSH, WSL or locally, through a small Hermes plugin. An optional relay on the

## 星数曲线

```mermaid
xychart-beta
    title "Hermes-Deck/hermes-deck 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-12", "2026-12-24", "2026-12-26"]
    y-axis "stars" 48 --> 51
    line [49, 50, 49, 50, 50]
```

2026-11-27 49 → 2026-12-26 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `73c8f054724b` · [字段定义](../../DATASET.md)*
