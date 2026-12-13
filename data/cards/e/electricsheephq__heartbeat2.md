# electricsheephq/heartbeat2

⭐ 172 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/electricsheephq/heartbeat2) · 个人维护

**让 Hermes agent 在消息间自主工作的唤醒/看护插件**

面向 Hermes agent 框架的插件，为 agent 提供消息间隔期间的主动工作机制：定时唤醒、确定性文件/进程/URL/事件看护器、长期角色（charter+notebook+rhythm）与自主支配时间，全部在每日轮次、消息数与支出预算内运行。调度状态存于 SQLite，重启后合并错过的触发；看护器条件满足前不消耗模型调用。通过 hermes plugins 命令安装，需 Hermes ≥0.21.6、Python ≥3.11，无需额外 API key。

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

- 确定性看护器在条件满足前不消耗模型调用
- 调度与声明持久化于 SQLite，重启后错过的触发合并为一次
- 每日轮次/消息/支出预算与静默时段控制
- 34 个确定性场景的基准套件（bench/）

## 适用场景

- 让 agent 盯 CI/构建日志，失败时主动发消息
- 给 agent 分派长期职责如维护发布说明
- 设置定时提醒与跟进检查
- 限制 agent 的消息频率与模型开销

## 场景标签

 · 领域:AI Agent 基础设施/插件

## 证据(README 行号)

> L16: hermes plugins install electricsheephq/heartbeat2 --enable
> L19: It needs Hermes ≥ 0.21.6 with a messaging gateway (Telegram, Discord, Slack, WhatsApp and the other gateway platfor
> L44: - **Same conversation, same model.** Every wake is a turn in the chat it belongs to, on that chat's own model. Ther

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/heartbeat2 星数(近 17 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 187
    line [15, 16, 17, 19, 20, 22, 23, 25, 26, 27, 29, 172, 171, 170, 171, 172, 172]
```

2026-11-14 15 → 2026-12-13 172（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3c9db8a3e06e` · [字段定义](../../DATASET.md)*
