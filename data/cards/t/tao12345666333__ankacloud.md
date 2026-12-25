# tao12345666333/ankacloud

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/tao12345666333/ankacloud) · [官网](https://ankacloud.moelove.info) · 个人维护 · 中文 README

**单用户自托管控制平面：为云端沙箱中的编码 agent 持久化记忆**

自托管的编码 agent 控制平面：agent 在一次性云沙箱中执行任务，而线程注册、沙箱生命周期、消息中继与记忆持久化由控制平面管理，跨任务保留记忆、人格与技能。架构为单 FastAPI 进程加单个 SQLite 文件，无需队列或 Redis，面向单操作者多线程的单用户场景。内置 agent 本体为未修改的 ankaloop，SOUL/IDENTITY/AGENTS.md 等配置集中管理并注入每个沙箱。支持 Web UI 与 Telegram 交互、看板视图、记忆面板与定时任务。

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

- 每个线程一个独立云沙箱，代码与 shell 在沙箱内隔离执行
- 跨线程共享的长期记忆，dreamer 定时将线程归档为长期记忆
- 支持多种沙箱后端（E2B/Luxor/Runta/GMI Cloud/InstaBox/Tensorlake/本地 Docker）
- 任意 OpenAI 兼容端点均可作为模型提供方

## 适用场景

- 让编码 agent 记住跨任务的决定与项目上下文
- 在手机上通过 Telegram 追踪和派发 agent 线程
- 本地 Docker 沙箱里试用编码 agent 而无需云沙箱账号

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2da44b4606c0` · [字段定义](../../DATASET.md)*
