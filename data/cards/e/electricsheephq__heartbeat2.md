# electricsheephq/heartbeat2

⭐ 171 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 组织维护

**为 Hermes agent 提供消息间隔间的定时唤醒、监视器与角色管理**

Hermes 平台的插件（Apache-2.0），让 agent 在消息之间持续工作：支持定时跟进、循环检查、基于文件/进程/URL/命令/事件的确定性 watcher、长期角色（含章程与笔记本）以及自主工作时段（own time）。无任务时不调用模型；watcher 条件满足前不产生模型调用。通过每日 turn 与消息上限、静音时段、每日花费上限等预算控制行为。调度与声明持久化在 SQLite，重启或休眠后错过的触发合并为一次。需 Hermes ≥ 0.21.6 及消息网关（Telegram/Discord/Slack/WhatsApp 等）或 0.23+ 的桌面/TUI 会话，Python ≥ 3.11，无需额外 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 watcher（文件/进程/URL/只读命令/Hermes 事件）条件满足前不消耗模型调用
- 调度与声明持久化在 SQLite，重启/休眠后错过的触发合并为一次
- 角色（roles）机制：章程、跨 turn 笔记本、自定节奏与每日预算
- 内置 34 个确定性场景的基准套件对比 naive heartbeat 实现

## 适用场景

- 让 agent 持续盯构建/日志/URL，只在变化时发消息
- 给 agent 分派长期职责（如整理 release notes）并设每日工作额度
- 设置一次性或循环提醒，由 agent 主动发起消息

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: hermes plugins install electricsheephq/heartbeat2 --enable
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor
> L44: - **Same conversation, same model.** Every wake is a turn in the chat it belongs to, on that chat's own model. Ther

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 187
    line [13, 14, 15, 16, 17, 19, 20, 22, 23, 25, 26, 27, 29, 172, 171]
```

2026-11-10 13 → 2026-12-06 171（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `441eefdff3e3` · [字段定义](../../DATASET.md)*
