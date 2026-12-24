# slashman413/cowork

⭐ 12 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/slashman413/cowork) · [官网](https://slashmantools.us/) · 个人维护

**给多 agent CLI 用户的自托管任务队列与 MCP 控制面**

自托管的 MCP 服务器与 Web 仪表盘，把 Claude Code、Codex、Gemini CLI、Hermes 等编码 agent 接入统一任务收件箱。核心机制包括配额超限时按链自动移交任务的 fallback 路由、远程机器通过 remote-agent-client 认领任务的集群模式、纯 JSON/Markdown 磁盘存储（无数据库），以及 285+ 内置角色 persona 与按部门的路由。仪表盘提供 CPU/GPU/内存遥测、任务卡片、日历例程与工件下载。MIT 许可，声明与 Anthropic 无关联。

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

- 配额/限流超限时按 fallback chain 自动移交任务（如 Claude Code→Hermes→Gemini→Ollama）
- 零数据库存储：纯 JSON 与 Markdown 文件
- 一行命令接入远程机器作 worker，任务认领为原子操作
- 285+ 内置专家 persona，覆盖 19 个部门路由

## 适用场景

- Claude Code 配额用尽后任务自动落到其他 agent 不丢上下文
- 把多台电脑的 GPU/模型组成本地 agent 车队
- 用 Web 仪表盘统一查看任务、worker 状态与硬件遥测
- 通过日历与 Recipes 管理定时与重复任务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L36: **Cowork solves this in one command.** It is an open-source control plane that connects all your coding agents into
> L4: **Self-hosted MCP server & Web Dashboard with auto-fallback chains, remote fleet execution, and zero-database storag
> L120: One self-hosted **Cowork hub** (MCP server + dark web dashboard + task inbox, plain

## 星数曲线

```mermaid
xychart-beta
    title "slashman413/cowork 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-14", "2026-12-24"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-03 10 → 2026-12-24 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `cb5bda352c25` · [字段定义](../../DATASET.md)*
