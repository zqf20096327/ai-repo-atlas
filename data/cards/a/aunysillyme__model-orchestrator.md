# aunysillyme/model-orchestrator

⭐ 72 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aunysillyme/model-orchestrator) · [官网](https://model-orchestrator.aunysillyme.dev) · 个人维护

**给 AI 编码 agent 的模型路由器：将常规工作分配到低成本模型**

以 npm 安装器形式发布，向 Claude Code、Codex、Antigravity CLI、Hermes、Grok、Qwen Code、OpenCode 等编码 agent 写入路由规则、子代理、hooks 与 lane runner 配置文件。机制包括：按任务类型（批量工作、阅读、评审、规划等）分级选择模型的决策树、8 个具名子代理、委托结果校验（退出码与 JSON 检查）、本地路由统计，以及某 lane 触发配额时切换到其他已安装工具。分 Level 1（单客户端）与 Level 2（多客户端协调）两档，需 Node.js 18+。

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

- 路由规则决策树按任务类型分配模型档位
- 8 个子代理与 Claude Code hooks 集成
- lane runner 记录每次运行的模型与成本并支持配额切换
- npx 一条命令交互式安装，支持 --dry-run 预览与时间戳备份

## 适用场景

- 让编码 agent 把常规任务交给低成本模型处理
- 在一个项目中协调多个编码 CLI 分工协作
- 查看本地模型路由分布与子代理活动统计

## 场景标签

`模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Model router for AI coding agents: routes routine work to cheaper models with routing rules, 8 subagents, hooks an
> L59: The package sits **above the request layer**: your agent reads the rules and picks the lane. Request-level proxies 
> L112: An HTTP proxy or gateway such as LiteLLM, Portkey, OpenRouter or claude-code-router swaps the model per request un

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/model-orchestrator 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 16 --> 77
    line [21, 22, 23, 26, 32, 36, 39, 47, 52, 56, 60, 67, 68, 69, 71, 72, 72]
```

2026-12-03 21 → 2027-01-02 72（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e11d2dd2eb69` · [字段定义](../../DATASET.md)*
