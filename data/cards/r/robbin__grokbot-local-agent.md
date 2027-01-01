# robbin/grokbot-local-agent

⭐ 105 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/robbin/grokbot-local-agent) · 个人维护 · 中文 README

**让 Grok Bot 把繁重任务委托给本地 Pi 代理并在完成时唤醒 Bot**

一组 Node.js 脚本，使 Grok Bot 能在同一台机器上把批量编辑、编码、长文档撰写等繁重工作委托给 Pi 编码代理执行，并通过 webhook 在任务完成后唤醒 Bot 进行验证与汇报。机制上，pi-task 为每个任务生成 ID、状态与产物目录，任务结束时发送最小通知事件；磁盘状态为事实来源，遗漏通知后可用 pending 命令恢复未上报结果。任务带 owner 归属过滤，防止多个 Bot 互相误报。运行需 Node 22+，需自行完成模型账号登录认证；作者声明其为轻量工具而非隔离沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pi-task 提供任务 ID、状态、产物目录与完成 webhook 通知
- owner 归属过滤与 pending/ack 机制区分不同 Bot 的任务
- 磁盘状态为事实来源，webhook 丢失后可恢复未上报结果
- 可选 pi-telegram-monitor 实时推送会话进度到 Telegram

## 适用场景

- 节省 Grok Bot 订阅额度，用独立模型账号跑批量任务
- 长耗时任务完成后自动唤醒 Bot 验证并汇报结果
- 多 Bot 环境下按 owner 追踪各自的委托任务

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: A small set of scripts that lets Grok Bot delegate work to Pi on the **same
> L63: 1. Grok Bot: conversation, orchestration, connectors and verification.
> L76: |`bin/pi-call.mjs`|One-shot RPC client: starts Pi, sends a prompt, waits for agent_settled and prints the final rep

## 星数曲线

```mermaid
xychart-beta
    title "robbin/grokbot-local-agent 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-26", "2027-01-01"]
    y-axis "stars" 103 --> 106
    line [104, 105, 105]
```

2026-12-23 104 → 2027-01-01 105（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `58bc527cb70f` · [字段定义](../../DATASET.md)*
