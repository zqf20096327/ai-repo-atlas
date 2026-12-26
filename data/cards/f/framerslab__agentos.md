# framerslab/agentos

⭐ 699 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 运行时框架：持久记忆+多agent协作**

面向构建持久化 AI agent 的 TypeScript 运行时，以 npm 包形式提供。核心机制包括：跨会话认知记忆（BM25+向量混合检索、RRF、Ebbinghaus 衰减、两层 Stacked GraphRAG）、SOUL.md 人格文件与 HEXACO 性格、默认开启的 PremiseContradictionGuardrail 假前提校验、agency() 七种策略的多 agent 团队与 workflow() DAG、node:vm/QuickJS 沙箱运行时工具锻造、流式 STT/TTS 与电话及 37 个消息渠道适配。要求 Node.js 22+。README 附带自建基准测试结果与月度预算配方。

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

- 认知记忆：混合 BM25+向量召回、RRF、交叉编码器重排与 Ebbinghaus 衰减
- 默认开启的假前提守卫，对既往承诺类声明做历史交叉核验
- agency() 支持 7 种团队策略并带 SpendBudget/CostGuard 支出上限
- 运行时工具锻造（node:vm / QuickJS WASM）与 SKILL.md 技能导出

## 适用场景

- 构建跨会话记住用户的客服/计费 copilot
- 做持久陪伴角色、家教或游戏 NPC
- 搭建带支出上限的多 agent 研究或工作流团队
- 打通网页聊天、WhatsApp 与电话渠道的语音助手

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L2:  AgentOS: Open-Source TypeScript Runtime for Persistent AI Agents
> L41: npm install @framers/agentos
> L127: |**15 Providers, Voice & Channels**|OpenAI, Anthropic, Gemini, Groq, Ollama, OpenRouter, Together, Mistral, xAI, a

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 691 --> 700
    line [693, 692, 693, 694, 695, 696, 698, 699, 699]
```

2026-11-27 693 → 2026-12-26 699（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b4cb2dd7b3e8` · [字段定义](../../DATASET.md)*
