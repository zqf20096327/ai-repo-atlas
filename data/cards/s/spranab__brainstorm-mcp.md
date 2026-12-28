# spranab/brainstorm-mcp

⭐ 76 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/spranab/brainstorm-mcp) · [官网](https://www.npmjs.com/package/brainstorm-mcp) · 个人维护

**多模型辩论式头脑风暴 MCP 服务器：让多个 LLM 互相批评并输出结构化综合**

以 MCP 服务器形式运行，编排 GPT、Gemini、DeepSeek、Claude 与本地 Ollama 模型进行多轮辩论，各模型相互批评对方回答，最终输出三要素综合：建议、关键权衡、最强分歧。提供三种运行模式：免 API key 的托管模式（借宿主环境的模型）、直连各提供商 API 的 API 模式、复用已装 agent CLI 走订阅的 CLI 模式。工具涵盖快速多模型对比、多模型代码评审（带严重度与裁决）、三种辩论风格与代码/架构上下文注入。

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

- 多轮辩论后输出 3-bullet 结构化综合（建议/权衡/最强分歧）
- 托管模式无需 API key，复用 Claude Code 环境中的模型
- CLI 模式自动检测 PATH 上的 agent CLI，用订阅而非 API 额度
- 提供 brainstorm_quick（10 秒内多模型视角）与多模型代码评审工具

## 适用场景

- 设计选型时让多个模型辩论后再下结论（如 GraphQL vs REST）
- 对代码 diff 做多模型安全评审并获取模型一致性分析
- 已有 agent CLI 订阅时以零 API 成本运行辩论

## 场景标签

`代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: brainstorm-mcp runs multi-round debates between GPT, Gemini, DeepSeek, Claude
> L44: - **Hosted mode** — No API keys needed. Uses models in your environment (Claude Opus/Sonnet/Haiku) via sub-agents
> L46: - **CLI mode** — Debate through agent CLIs you already have (`claude`, `codex`, and more) so debates run on your **

## 星数曲线

```mermaid
xychart-beta
    title "spranab/brainstorm-mcp 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-14", "2026-12-28"]
    y-axis "stars" 73 --> 77
    line [74, 75, 76, 76]
```

2026-11-29 74 → 2026-12-28 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5b1dab74dcc8` · [字段定义](../../DATASET.md)*
