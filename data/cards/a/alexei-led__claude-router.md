# alexei-led/claude-router

⭐ 54 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/alexei-led/claude-router) · 个人维护

**为 Claude Code 每轮自动选择模型与 effort 的路由插件**

以 Claude Code 插件形式运行的模型路由器：每轮提示词先交给可选择的分类器（默认 Jev，也可用 Clef、OpenAI、Valar 或本地 Ollama）评估档位，再结合缓存、上下文、策略等本地规则路由到 micro/low/medium/high 档对应的模型与 effort，路由结果与理由显示在提示框上方。支持 /router 面板开关、档位固定、cost/balanced/quality 模式与思考量关键词；Usage 页按 token 估算相对无路由的成本。README 明示节省与回答质量未经测量，成本为牌价估算。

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

- 每轮自动分类提示并路由到四档模型/effort，路由原因可见
- 分类器可选：Jev（默认）、Clef、OpenAI、Valar、本地 Ollama（默认不出本机）
- /router 面板：档位固定、cost/balanced/quality 模式、决策记录
- 配 claude-proxy 的 model-proxy 档可在单会话中混用多家原生模型 API

## 适用场景

- 混合轻重任务的 Claude Code 会话按轮次自动分配模型档位
- 想让提示词分类留在本机时选择本地 Ollama 分类器
- 按 cost/balanced/quality 模式调整路由倾向并查看决策依据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: **For Claude Code users with mixed work: each turn gets a fitting model and effort, picked automatically and shown a
> L22: You need a Claude Code version at or above `MIN_CLAUDE_CODE` in `lib/config.mjs` (on an older one the router names 
> L13:   B["2 · Route<br/>Opus 5.5 · xhigh<br/>local rules weigh cache, context, holds, policy"]

## 星数曲线

```mermaid
xychart-beta
    title "alexei-led/claude-router 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 32 --> 56
    line [34, 40, 41, 44, 46, 47, 48, 49, 50, 52, 53, 54, 54]
```

2026-11-06 34 → 2026-12-06 54（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8546fab11b84` · [字段定义](../../DATASET.md)*
