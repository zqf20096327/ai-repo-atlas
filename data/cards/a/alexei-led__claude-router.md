# alexei-led/claude-router

⭐ 52 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**为 Claude Code 每轮对话自动选模型与努力等级的插件**

以 Claude Code 插件形式运行的路由器：每轮提交提示词时由可选的分类器（默认 Jev，亦可用 Clef、OpenAI 或本地 Ollama 模型）评估任务档位（micro/low/medium/high），结合本地规则考量缓存、上下文与策略后路由到对应模型与努力等级。提供提示栏上方的桌面路由条展示路由原因、会话与用量统计、估算成本对比，以及档位钉住、成本/平衡/质量模式切换与提示词关键词控制。需满足最低 Claude Code 版本及一个分类器凭据或本地 Ollama；节省与答案质量未做测量，成本为牌价估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮自动路由模型与努力等级，提示栏展示路由决策与原因
- 四种分类器可选，本地 Ollama 分类时提示词不出本机
- /router 面板提供档位钉住、模式切换与逐轮决策查看
- 用量页按 7 天等周期展示估算成本对比

## 适用场景

- 混合轻重任务时让每轮对话自动匹配模型档位
- 监控 Claude Code 会话的用量与估算成本
- 隐私敏感场景用本地 Ollama 分类器做路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **For Claude Code users with mixed work: each turn gets a fitting model and effort, picked automatically and shown a
> L13:   B["2 · Route<br/>Opus 5.5 · xhigh<br/>local rules weigh cache, context, holds, policy"]
> L22: You need a Claude Code version at or above `MIN_CLAUDE_CODE` in `lib/config.mjs` (on an older one the router names 

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30"]
    y-axis "stars" 33 --> 53
    line [34, 35, 36, 34, 40, 41, 44, 46, 47, 48, 49, 50, 52, 52]
```

2026-10-28 34 → 2026-11-30 52（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `04651d1e1686` · [字段定义](../../DATASET.md)*
