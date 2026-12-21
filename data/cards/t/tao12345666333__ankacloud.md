# tao12345666333/ankacloud

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/tao12345666333/ankacloud) · [官网](https://ankacloud.moelove.info) · 个人维护 · 中文 README

**给开发者的编码 agent 云沙箱单用户控制平面，跨任务保留记忆**

自托管的编码 agent 控制平面：agent 在一次性云沙箱中执行任务，而记忆、人设与技能持久保存在控制平面并注入每个沙箱。架构为一个 FastAPI 进程加一个 SQLite 文件，单用户多线程设计，运行未经修改的 ankaloop 作为工作 agent。提供 Web UI 与 Telegram 通道、看板视图、内存面板、项目绑定仓库自动开 PR、GitHub 凭据注入、MCP 工具与定时任务。沙箱默认 E2B，也支持 Luxor、Runta、GMI Cloud、自托管 E2B 及本地 Docker。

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

- 沙箱一次性丢弃，记忆/人设/技能跨任务持久
- 单 FastAPI 进程 + SQLite，无队列无 Redis，自托管
- 支持 E2B/Luxor/Runta/GMI Cloud/本地 Docker 等沙箱后端
- Telegram 通道、看板视图与内存面板（MEMORY/SOUL/IDENTITY 编辑）

## 适用场景

- 自托管管理多个编码 agent 线程并保留长期记忆
- 为每个任务在隔离沙箱中执行代码并自动开 PR
- 通过手机 Telegram 与同一控制平面交互派发任务

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: A self-hosted control plane for coding agents that run in disposable cloud sandboxes — where the
> L23: One FastAPI process, one SQLite file, no queue, no Redis — single-user by design: one operator,
> L40: - **The agent is barely modified.** The control plane only commands: thread registry, sandbox

## 星数曲线

```mermaid
xychart-beta
    title "tao12345666333/ankacloud 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-17", "2026-12-21"]
    y-axis "stars" 13 --> 25
    line [14, 16, 19, 20, 21, 23, 24]
```

2026-11-29 14 → 2026-12-21 24（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2ffa2d5b5a0f` · [字段定义](../../DATASET.md)*
