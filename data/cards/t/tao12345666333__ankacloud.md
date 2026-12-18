# tao12345666333/ankacloud

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/tao12345666333/ankacloud) · [官网](https://ankacloud.moelove.info) · 个人维护 · 中文 README

**自托管编码 agent 控制平面：沙箱可弃、记忆与人格跨任务保留**

面向单操作者的自托管控制平面，管理运行在一次性云沙箱中的编码 agent。每个线程对应一个隔离沙箱，代码、shell 与网络均在沙箱内执行；控制平面负责线程注册、沙箱生命周期、消息转发与记忆持久化，工作的 agent 本体不做修改。记忆、人格（SOUL/IDENTITY/AGENTS.md）与技能集中存储并注入每个沙箱。架构为单个 FastAPI 进程加一个 SQLite 文件，无队列、无 Redis。提供 Web UI、看板视图、Telegram 接入、MCP 工具与定时任务。沙箱后端默认 E2B，模型接入任意 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个线程一个云沙箱，沙箱可丢弃但记忆跨任务持续
- SOUL/IDENTITY/skills 集中管理并注入每个沙箱
- 单 FastAPI 进程 + SQLite，无队列无 Redis，单用户设计
- 支持 Telegram 通道、远程 MCP 工具与定时 prompt

## 适用场景

- 让编码 agent 在隔离沙箱里干活，同时保留长期决策记忆
- 在手机上通过 Telegram 查看和派发线程任务
- 集中管理多个编码 agent 的项目仓库、密钥与技能配置

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: A self-hosted control plane for coding agents that run in disposable cloud sandboxes — where the
> L23: One FastAPI process, one SQLite file, no queue, no Redis — single-user by design: one operator,
> L40: - **The agent is barely modified.** The control plane only commands: thread registry, sandbox

## 星数曲线

```mermaid
xychart-beta
    title "tao12345666333/ankacloud 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-17", "2026-12-18"]
    y-axis "stars" 13 --> 24
    line [14, 16, 19, 20, 21, 23, 23]
```

2026-11-29 14 → 2026-12-18 23（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `508cb576b92e` · [字段定义](../../DATASET.md)*
