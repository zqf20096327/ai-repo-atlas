# framerslab/agentos

⭐ 699 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 运行时：跨会话记忆、多智能体编排与工具锻造**

开源 TypeScript 的 AI agent 运行时框架，通过统一 API 接入 15 个 LLM provider。核心机制包括：Generalized Mind Instances（GMI）持久化人格与跨会话记忆（SOUL.md 工作区、HEXACO 人格、Ebbinghaus 记忆衰减、GraphRAG）、agency() 多智能体编排（7 种策略）、QuickJS WASM 运行时工具锻造、默认开启的 PremiseContradictionGuardrail 护栏、流式语音/电话通道，以及跨平台 SQL 存储。需要 Node.js 22+，通过 npm 安装或源码构建，密钥经环境变量配置。附 Apache-2.0 基准测试套件与可运行示例。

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

- GMI 持久人格与跨会话认知记忆（HEXACO、Ebbinghaus 衰减、GraphRAG）
- agency() 多智能体编排：7 种策略、HITL 审批门、运行时专家生成
- QuickJS WASM 运行时工具锻造，可导出 SKILL.md
- 内置 PremiseContradictionGuardrail 反迎合护栏，默认开启于 gmi()/souledAgent()

## 适用场景

- 构建需要跨会话记住用户状态与人格的对话 agent
- 编排多智能体团队跨不同 LLM provider 协作
- 为 agent 添加语音、电话与多渠道（Telegram/Discord/Slack 等）接入
- 基于 LongMemEval 等公开基准复现记忆能力评测

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: # AgentOS — Open-Source TypeScript Runtime for Persistent AI Agents (GMIs)
> L7: **Open-source TypeScript runtime for AI agents that remember across sessions, adapt personality and mood, orchestrat
> L98: |**15 LLM Providers**|OpenAI, Anthropic, Gemini, Groq, Ollama, OpenRouter, Requesty, Opper, LiteLLM, Together, Mist

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 690 --> 700
    line [691, 693, 692, 693, 694, 695, 696, 698, 699, 699]
```

2026-11-25 691 → 2026-12-24 699（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb3b5fb39add` · [字段定义](../../DATASET.md)*
