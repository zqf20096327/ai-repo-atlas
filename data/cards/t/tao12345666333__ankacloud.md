# tao12345666333/ankacloud

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tao12345666333/ankacloud) · [官网](https://ankacloud.moelove.info) · 个人维护

**给单人用的 coding agent 云沙箱控制面，跨任务保留记忆**

自托管的控制平面，管理运行在一次性云沙箱中的编码 agent：每个线程对应一个沙箱，代码、shell 与网络执行均在沙箱内隔离；agent 的记忆、人设与技能持久化在控制平面并注入每个沙箱，沙箱销毁后对话与事件流仍可回放。架构为单 FastAPI 进程加 SQLite 文件，无队列无 Redis；agent 本体为未修改的 ankaloop，控制平面仅负责线程注册、沙箱生命周期、消息转发与记忆持久化。支持 Web UI 与 Telegram 交互，沙箱提供方含 E2B、本地 Docker 等，模型端点为任意 OpenAI 兼容地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨任务持久记忆：沙箱一次性丢弃，MEMORY.md/SOUL/IDENTITY 长期保留
- 单进程架构：一个 FastAPI 进程加一个 SQLite 文件，无队列无 Redis
- 多沙箱提供方：E2B 默认，支持本地 Docker、Luxor、Runta、GMI Cloud 等
- Telegram 通道与家庭会话 agent 调度线程任务

## 适用场景

- 自托管管理在云沙箱中运行的编码 agent
- 让 agent 跨会话记住仓库背景与此前决策
- 通过手机 Telegram 追踪和派发后台编码任务

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: A self-hosted control plane for coding agents that run in disposable cloud sandboxes — where the
> L23: One FastAPI process, one SQLite file, no queue, no Redis — single-user by design: one operator,
> L40: - **The agent is barely modified.** The control plane only commands: thread registry, sandbox

## 星数曲线

```mermaid
xychart-beta
    title "tao12345666333/ankacloud 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 13 --> 26
    line [14, 16, 19, 20, 21, 23, 24, 25, 25]
```

2026-11-29 14 → 2026-12-25 25（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2a8c5717ee52` · [字段定义](../../DATASET.md)*
