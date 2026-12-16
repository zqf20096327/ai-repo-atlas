# electricsheephq/heartbeat2

⭐ 425 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 组织维护

**为 Hermes agent 提供定时唤醒、监视器与角色管理的插件**

Hermes agent 的插件，为其在消息之间提供工作能力：一次性跟进、周期性检查、确定性文件/进程/URL/命令监视器，以及带章程与笔记本的常设角色。调度与声明持久化在 SQLite，无工作时模型不产生调用，设置每日轮次/消息/花费预算与静默时段。需 Hermes ≥ 0.21.6（桌面/TUI 需 0.23+）与 Python ≥ 3.11，经 hermes 插件命令安装，无额外 API key。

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

- 确定性监视器在条件满足前不产生模型调用
- SQLite 持久化调度，重启/休眠后错过的触发合并为一次
- 每日轮次、消息、可选花费上限与静默时段预算控制
- 34 个确定性场景的基准套件对比 naive heartbeat 行为

## 适用场景

- 让 agent 盯构建/测试日志，失败时主动在会话里报告
- 让 agent 定时跟进事项（如发票是否已发）
- 给 agent 分派常设职责（如每周整理发布说明）
- 限制 agent 每日轮次与花费，避免消息轰炸

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Give your Hermes agent a working life between messages: wakes, watchers and roles, within daily turn and message c
> L16: hermes plugins install electricsheephq/heartbeat2 --enable
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 465
    line [16, 17, 19, 20, 22, 23, 25, 26, 27, 29, 172, 171, 170, 171, 172, 237, 423, 425]
```

2026-11-17 16 → 2026-12-16 425（+409）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `5e9773213351` · [字段定义](../../DATASET.md)*
