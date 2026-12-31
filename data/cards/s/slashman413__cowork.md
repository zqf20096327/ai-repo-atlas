# slashman413/cowork

⭐ 12 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/slashman413/cowork) · [官网](https://slashmantools.us/) · 个人维护

**自托管多 agent 任务队列与 MCP 控制平面，统一分发编码 agent 任务**

自托管 MCP 服务器加 Web 仪表盘，将 Claude Code、Codex、Gemini CLI、Hermes 等编码 agent 接入统一任务收件箱。核心机制：任务以 JSON/Markdown 文件存储（无数据库），dispatcher 按两级路由（部门→persona）沿 agent fallback 链执行，配额耗尽时原子交接给下一 agent 并保留状态。支持远程 worker 机器认领任务、285+ 内置专家 persona、CPU/GPU/内存遥测仪表盘。提供 Docker 镜像与源码脚本两种部署方式；另有 US$19/月的可选 Pro 模板层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent fallback 链：配额/限流时保留状态并原子交接下一 agent
- 零数据库存储：纯 JSON 与 Markdown 文件
- 285+ 内置专家 persona，覆盖 19 个部门路由
- 一条命令接入远程 worker 机器组成集群

## 适用场景

- 多个编码 CLI agent 之间统一分发与排队开发任务
- API 限流时自动切换到备用 agent 而不丢失任务上下文
- 用多台机器（笔记本/Mac Studio/云主机）组成远程执行集群
- 通过仪表盘监控 agent 运行状态与硬件指标

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L89: **Cowork solves this in one command.** It is an open-source control plane that connects all your coding agents into
> L91: - 🔀 **Smart Fallback Chains:** Route tasks from Claude Code ➔ Hermes ➔ Gemini ➔ Ollama. When an API limits out, Cow
> L157: One self-hosted **Cowork hub** (MCP server + dark web dashboard + task inbox, plain

## 星数曲线

```mermaid
xychart-beta
    title "slashman413/cowork 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-14", "2026-12-31"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-03 10 → 2026-12-31 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `01d39943764d` · [字段定义](../../DATASET.md)*
