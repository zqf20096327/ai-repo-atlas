# spranab/brainstorm-mcp

⭐ 76 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/spranab/brainstorm-mcp) · [官网](https://www.npmjs.com/package/brainstorm-mcp) · 个人维护

**让多个大模型在编辑器内多轮辩论并输出结构化综合的 MCP 服务器**

以 MCP 服务器形式运行的工具：组织 GPT、Gemini、DeepSeek、Claude 及本地 Ollama 等模型进行多轮辩论，各模型互相 critique，最终返回含建议、关键权衡、最大分歧的三点综合结论。支持三种运行方式：托管模式（通过宿主如 Claude Code 的子代理调用模型，无需 API key）、API 模式（直连各家 API）、CLI 模式（调用 PATH 上的 agent CLI，走订阅额度）。还提供快速多模型视角、多模型代码评审工具，及红队/苏格拉底辩论风格。面向在编辑器中使用 AI 辅助决策与代码评审的开发者。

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

- 多轮辩论机制：各模型读取并 critique 彼此的回答
- 三种模式：托管（零 API key）、直连 API、调用本地 agent CLI 走订阅额度
- 提供 brainstorm/brainstorm_quick/brainstorm_review 等 7 个 MCP 工具
- 支持注入代码、diff、架构文档作为辩论上下文

## 适用场景

- 就 GraphQL vs REST 等技术选型让多模型辩论给出权衡
- 用多个模型交叉评审 diff 并得到带严重级别的结论
- 无 API key 环境下借助 Claude Code 托管模式直接使用

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: brainstorm-mcp runs multi-round debates between GPT, Gemini, DeepSeek, Claude
> L43: - **Hosted mode** — No API keys needed. Uses models in your environment (Claude Opus/Sonnet/Haiku) via sub-agents
> L242: |Tool|Description|Annotation|

## 星数曲线

```mermaid
xychart-beta
    title "spranab/brainstorm-mcp 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-10", "2026-12-14", "2026-12-19"]
    y-axis "stars" 72 --> 77
    line [73, 74, 75, 76, 76]
```

2026-11-20 73 → 2026-12-19 76（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `52f96005effa` · [字段定义](../../DATASET.md)*
