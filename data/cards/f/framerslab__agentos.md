# framerslab/agentos

⭐ 696 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript 开源 AI agent 运行时：记忆、多智能体、工具锻造**

面向开发者的 TypeScript agent 框架/运行时，提供跨会话持久记忆（GMI、SOUL.md 工作区、HEXACO 人格、Ebbinghaus 记忆机制、Stacked GraphRAG）、7 种多智能体编排策略（agency()/workflow()）、运行时工具锻造（QuickJS WASM/node:vm）、guardrails、语音/电话与 37 个渠道包。通过统一 API 接入 15 家 LLM 提供商并默认启用提供商自动回退。需 Node.js 22+，npm 安装或源码构建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话持久记忆与人格（GMI、SOUL.md、HEXACO、混合检索与本地重排）
- 7 种多智能体编排策略（sequential/parallel/debate/review-loop/hierarchical/graph/panel）及 HITL 门控
- forge_tool 运行时工具锻造，输出 SKILL.md
- 15 家 LLM 提供商统一 API，多 key 池与默认回退

## 适用场景

- 构建带长期记忆和人格的持久化对话 agent
- 编排多智能体团队协作完成复杂任务
- 接入多个 LLM 提供商并配置自动回退
- 为 agent 添加语音、电话及 Telegram/Discord/Slack 等渠道

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source TypeScript runtime for AI agents that remember across sessions, adapt personality and mood, orchestrat
> L84: |**15 LLM Providers**|OpenAI, Anthropic, Gemini, Groq, Ollama, OpenRouter, Requesty, Opper, LiteLLM, Together, Mist
> L98: |**`agency()`**|Multi-agent teams with 7 strategies, HITL approval gates, structured output, provenance, and runtim

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 690 --> 697
    line [691, 693, 692, 693, 694, 695, 696, 696]
```

2026-11-18 691 → 2026-12-17 696（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ad54569e573e` · [字段定义](../../DATASET.md)*
