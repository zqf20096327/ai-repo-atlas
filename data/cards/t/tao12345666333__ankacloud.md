# tao12345666333/ankacloud

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tao12345666333/ankacloud) · [官网](https://ankacloud.moelove.info) · 个人维护 · 中文 README

**个人自托管的编码 agent 控制平面：沙箱即用即弃、记忆长期保留**

自托管的单用户控制平面，管理运行在一次性云沙箱中的编码 agent：一个线程对应一个沙箱，代码、shell 与网络均在沙箱内隔离执行；而 agent 的记忆、人格（SOUL/IDENTITY/AGENTS.md）与技能集中保存在控制平面并注入每个沙箱，实现跨任务延续。架构为单 FastAPI 进程加 SQLite，无队列无 Redis；沙箱提供方默认 E2B，也支持本地 Docker 与多家云沙箱服务；模型接入任意 OpenAI 兼容端点。提供 Web UI、看板视图、Telegram 通道与定时任务。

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

- 一线程一沙箱，记忆在控制平面跨任务持久化
- SOUL/IDENTITY/skills 集中管理并注入每个沙箱
- 支持 E2B、本地 Docker 及多家云沙箱提供方
- Web UI 看板、Telegram 通道、MCP 工具与定时提示

## 适用场景

- 让编码 agent 记住此前项目决策，跨线程持续协作
- 在隔离沙箱中让 agent 改代码并自动开 PR
- 通过手机 Telegram 查看和派发 agent 任务
- 自托管管理个人的多个后台 agent 线程

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: A self-hosted control plane for coding agents that run in disposable cloud sandboxes — where the
> L23: One FastAPI process, one SQLite file, no queue, no Redis — single-user by design: one operator,
> L40: - **The agent is barely modified.** The control plane only commands: thread registry, sandbox

## 星数曲线

```mermaid
xychart-beta
    title "tao12345666333/ankacloud 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 19 --> 32
    line [20, 21, 23, 24, 25, 26, 31, 31]
```

2026-12-04 20 → 2027-01-02 31（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `534e9b36686f` · [字段定义](../../DATASET.md)*
