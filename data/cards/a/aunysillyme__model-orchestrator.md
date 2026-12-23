# aunysillyme/model-orchestrator

⭐ 69 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/aunysillyme/model-orchestrator) · [官网](https://model-orchestrator.aunysillyme.dev) · 个人维护

**为 AI 编码 agent 配置模型路由：把常规任务分给更便宜的模型**

一个 npm 安装器包：向 Claude Code、Codex、Antigravity CLI 等 AI 编码 agent 写入路由规则、8 个子 agent 定义、hooks 与 lane runner，按任务类型（批量工作、阅读、审查、规划等）把工作分配到不同模型层级，以降低常规任务的成本。安装器交互式检测已装工具、生成项目规则文件并自动备份原文件，附带 `aunx route` 确定性建议与本地路由指标。README 声明其位于请求层之上，不替代 HTTP 代理/网关，两者可组合使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 路由规则决策树：按批量工作/阅读/审查/规划/构建分类分派模型
- 8 个子 agent 与 Claude Code hooks 的一键安装，含时间戳备份与卸载保留
- lane runner 记录每 run 的模型/effort/退出码，支持配额后跨计费池 fallback
- 支持多客户端：Claude Code、Codex、Antigravity CLI、Grok、Hermes 等

## 适用场景

- 让编码 agent 的常规任务走便宜模型，困难决策走强推理模型
- 管理多个 AI 编码 CLI 之间的任务委派与配额切换
- 审计已委派任务实际使用的模型与结果校验

## 场景标签

`模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Model router for AI coding agents: routes routine work to cheaper models with routing rules, 8 subagents, hooks an
> L55: The package sits **above the request layer**: your agent reads the rules and picks the lane. Request-level proxies 
> L100: An HTTP proxy or gateway such as LiteLLM, Portkey, OpenRouter or claude-code-router swaps the model per request un

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/model-orchestrator 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16 --> 73
    line [20, 21, 22, 23, 26, 32, 36, 39, 47, 52, 56, 60, 67, 68, 69, 69]
```

2026-11-24 20 → 2026-12-23 69（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d9255f73a081` · [字段定义](../../DATASET.md)*
