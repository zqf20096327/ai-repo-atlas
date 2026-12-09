# Oolab-labs/patchwork-os

⭐ 33 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Oolab-labs/patchwork-os) · [官网](https://patchworkos.com) · 个人维护

**本地优先的 agent 决策层：风险动作先经审批再执行**

一个本地优先的运行时，定位在 agent 冲动与动作之间：按影响半径对动作分级，可逆动作直接执行，高风险动作进入审批队列并附证据；worker（具名 agent）按履历逐步获得自主权，每次决策生成可回放的 receipt。提供 YAML recipes、cron/webhook/git 等触发器、45+ 服务连接器，以及 180 个 MCP 工具的 IDE 桥。面向已让 agent 操作真实系统（仓库、邮箱、生产服务）的开发者与技术运维。需 Node 22.5+，支持 macOS/Linux/原生 Windows；安全特性是否启用取决于安装方式（governed/compat 配置档案）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按影响半径分级的审批队列与 `patchwork panic` 全局写阻断开关
- worker 依行动类型按履历获得自主权，可一行 YAML 设上限
- 180 个 MCP 工具的 IDE 桥，支持 VS Code/Cursor/Windsurf 及 JetBrains 插件
- 多模型驱动：Claude、GPT、Gemini、Grok、Ollama

## 适用场景

- 让 agent 自动处理 GitHub issue、邮件分诊时对高风险写操作先行人工审批
- 在编辑器里给 Claude Code 接入诊断、LSP、调试器等 180 个 MCP 工具
- 用 YAML recipes 把 cron/webhook/git 事件串成自动化工作流
- 审计 agent 曾经执行过什么、为何被允许执行

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Every AI-agent horror story ends the same way: an action nobody stopped to question. Patchwork OS is the layer betw
> L118: **As an automation runtime** — recipes, workers, connectors, the decision layer. Needs `~/.patchwork` and a model 

## 星数曲线

```mermaid
xychart-beta
    title "Oolab-labs/patchwork-os 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-12-09"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-10 32 → 2026-12-09 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `14621abdae6b` · [字段定义](../../DATASET.md)*
