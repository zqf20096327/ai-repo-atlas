# forge-town/ordine

⭐ 28 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/forge-town/ordine) · [官网](https://ordine.ai) · 组织维护 · 中文 README

**多智能体工作流编排框架：DAG 流水线+任意 agent 执行器**

TypeScript 编写的 AI Agent 优先工作编排框架：将类型化操作组合成 DAG 流水线，由 Claude、GPT、Gemini 或自研 agent 或脚本执行器运行，内置后台任务追踪（实时进度与 trace）、插件扩展机制与代码质量内置插件。提供 npm 一键安装（需 Docker 运行 PostgreSQL）、源码开发（bun）两种路径，并自带 stdio MCP 服务器与 Codex CLI/Claude Code/OpenCode 安装器，默认安全策略区分读/可逆写/不可逆删除。当前处于 Preview 阶段，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 类型化操作组合成 DAG 流水线，agent 作为主要运行时
- 插件机制扩展对象类型、操作与领域工作流
- 内置 stdio MCP 服务器，支持 Codex/Claude Code/OpenCode 一键接入
- 后台任务实时进度与 trace 追踪

## 适用场景

- 把分散的自动化脚本编排成多步骤流水线
- 让编码 agent 通过 MCP 操作编排任务
- 代码质量或数据处理的自动化流程搭建

## 场景标签

`多智能体` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: The open-source AI Agent first work orchestration framework.
> L21: Ordine is an **AI Agent first work Orchestration framework** that lets you define typed operations, compose them in

## 星数曲线

```mermaid
xychart-beta
    title "forge-town/ordine 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-26 28 → 2026-12-25 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8819858d1e71` · [字段定义](../../DATASET.md)*
