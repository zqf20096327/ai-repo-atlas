# aunysillyme/model-orchestrator

⭐ 71 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/aunysillyme/model-orchestrator) · [官网](https://model-orchestrator.aunysillyme.dev) · 个人维护

**为 AI 编码 agent 配置模型路由：常规任务分流到更低成本模型**

一个 npm 安装器，向已有编码 agent 的项目写入路由规则、8 个子代理、hooks 和 lane runner，使主 agent 按任务类型（批量工作、阅读、审查、规划等）把工作分配到不同模型层级。支持 Level 1（单客户端）与 Level 2（多客户端协调），提供安装验证、回滚备份、--dry-run 预览、本地路由指标与配额耗尽时切换 lane。包本身位于请求层之上，实际 API 调用仍由 agent 或底层代理完成。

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

- 路由规则决策树：按任务类型分配轻量模型或强推理模型
- 8 个子代理与 Claude Code hooks 的项目级安装
- lane runner 记录每次运行的模型/成本并提供退出码校验
- 交互式安装器带 --dry-run 预览与时间戳备份回滚

## 适用场景

- 让常规编码任务路由到低成本模型，困难任务用更强模型
- 在 Claude Code、Codex 等多个 CLI 之间协调任务委派
- 用现有订阅内的模型搭建多 agent 分工流程

## 场景标签

`模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Model router for AI coding agents: routes routine work to cheaper models with routing rules, 8 subagents, hooks an
> L59: The package sits **above the request layer**: your agent reads the rules and picks the lane. Request-level proxies 
> L111: An HTTP proxy or gateway such as LiteLLM, Portkey, OpenRouter or claude-code-router swaps the model per request un

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/model-orchestrator 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 76
    line [20, 21, 22, 23, 26, 32, 36, 39, 47, 52, 56, 60, 67, 68, 69, 71, 71]
```

2026-11-26 20 → 2026-12-25 71（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `efafbbeb3f1c` · [字段定义](../../DATASET.md)*
