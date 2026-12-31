# aunysillyme/model-orchestrator

⭐ 72 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aunysillyme/model-orchestrator) · [官网](https://model-orchestrator.aunysillyme.dev) · 个人维护

**为 AI 编码 agent 安装模型路由规则：例行任务分流到更便宜模型**

以 npm 安装器形式分发，向 Claude Code、Codex、Antigravity CLI、Hermes、Grok、Qwen Code、OpenCode 等 agent 项目写入路由规则、8 个子代理、hooks 与 lane runner，按任务类型（批量工作、阅读、评审、构建等）在轻量模型与强推理模型之间分配工作。支持单客户端（Level 1）与多客户端协调（Level 2），带本地路由指标、--dry-run 预览、时间戳备份与卸载恢复。作者声明其工作在请求层之上，不替代 HTTP 代理/网关。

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

- 交互式安装器为各 agent 写入路由决策树、8 个子代理与 hooks
- lane runner 提供退出码、文件/JSON 校验、配额用尽时切换 lane
- Level 2 多客户端协调：指定主 agent 与 helper，逐任务检查 provider/模型/成本
- 本地路由指标与 --dry-run、--verify、--no-apply 等控制开关

## 适用场景

- 让编码 agent 的例行任务走轻量模型、难任务走强推理模型以控制开销
- 在同一项目中协调多个编码 CLI 分工协作
- 为已订阅的多家 AI 工具配置统一路由规则而不额外购 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Model router for AI coding agents: routes routine work to cheaper models with routing rules, 8 subagents, hooks an
> L59: The package sits **above the request layer**: your agent reads the rules and picks the lane. Request-level proxies 
> L112: An HTTP proxy or gateway such as LiteLLM, Portkey, OpenRouter or claude-code-router swaps the model per request un

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/model-orchestrator 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 16 --> 77
    line [21, 22, 23, 26, 32, 36, 39, 47, 52, 56, 60, 67, 68, 69, 71, 72, 72]
```

2026-12-01 21 → 2026-12-31 72（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0ffc0945c55b` · [字段定义](../../DATASET.md)*
