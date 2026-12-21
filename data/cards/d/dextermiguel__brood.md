# dextermiguel/brood

⭐ 18 · Elixir · MIT · 推送 2026-12-20 · [GitHub](https://github.com/dextermiguel/brood) · [官网](https://broodagent.com) · 个人维护

**单守护进程管理多编码 agent 协作的开源 harness**

基于 Elixir/OTP 的本地编码 agent harness：一个守护进程监督多个具名 agent lane（orchestrator/researcher/implementer/curator），lane 之间用真实消息传递工作，各自持有 transcript、SOUL.md 记忆与模型配置，崩溃只重启单个 lane。所有 agent 仅通过一个持久化 Elixir REPL 工具操作；每个工具结果带 token 成本，agent 自行调用 prune/compact 控制上下文，prune 可逆且不重写 JSONL transcript。通过终端 TUI 或 Telegram 交互，提供 docker compose 网关自托管方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 具名持久 agent lane 相互消息传递，可选隔离 git worktree
- 自修剪上下文：token 记账、可逆 prune 与原地 compact
- 单工具 elixir_repl 承载读取、MCP、扩展与零成本 Scheduler 监视器
- CLI 订阅/云 API/本地模型三类 provider 接入，支持会话中 /model 切换

## 适用场景

- 让多个编码 agent 分工协作完成实现与调研任务
- 复用已有的 Claude Code/Codex/Antigravity 订阅跑 headless swarm
- 用本地 ollama/llama.cpp 模型运行编码 agent
- 通过 Telegram 远程查看与指挥 agent 任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A swarm of durable coding agents on one Elixir/OTP daemon.**
> L25: Brood is a local, code-mode coding harness. One daemon supervises a **brood** of named agent lanes — an orchestrato
> L122: |Kind|Providers|How it connects|

## 星数曲线

```mermaid
xychart-beta
    title "dextermiguel/brood 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 4 --> 19
    line [5, 13, 15, 16, 18, 18]
```

2026-12-09 5 → 2026-12-21 18（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6d5542bd47a3` · [字段定义](../../DATASET.md)*
