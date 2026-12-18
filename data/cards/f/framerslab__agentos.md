# framerslab/agentos

⭐ 698 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 运行时：持久记忆、多智能体编排与工具锻造**

以 npm 包发布的 TypeScript agent 框架/运行时：提供 agent()、agency()、AgentOS.create() 等 API，覆盖会话记忆与 HEXACO 人格、7 种多智能体编排策略、QuickJS WASM 运行时工具锻造、RAG、护栏与语音/电话通道。跨 15 家 LLM 提供商统一接入并默认开启提供商回退，支持 SQLite/PostgreSQL/IndexedDB 存储。需 Node.js 22+ 与对应提供商 API key，内置 LongMemEval 基准套件与 OpenTelemetry 追踪。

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

- 统一 API 接入 15 家 LLM 提供商，默认自动回退
- 7 种多智能体编排策略（sequential/parallel/debate/review-loop/hierarchical/graph/panel）
- 运行时工具锻造：agent 在 QuickJS WASM 中生成、测试并验证工具，导出 SKILL.md
- 认知记忆（Ebbinghaus 衰减、GraphRAG、本地重排）与默认开启的前提矛盾护栏

## 适用场景

- 构建需要跨会话持久记忆与人格一致性的 agent 应用
- 编排多智能体团队协作完成分阶段任务
- 接入多家 LLM 提供商并需要自动回退与成本追踪
- 为语音/电话、聊天渠道（Telegram/Discord/Slack 等）构建 agent 接入层

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source TypeScript runtime for AI agents that remember across sessions, adapt personality and mood, orchestrat
> L98: |**15 LLM Providers**|OpenAI, Anthropic, Gemini, Groq, Ollama, OpenRouter, Requesty, Opper, LiteLLM, Together, Mist

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 690 --> 699
    line [691, 693, 692, 693, 694, 695, 696, 698]
```

2026-11-19 691 → 2026-12-18 698（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fcecdd0758a1` · [字段定义](../../DATASET.md)*
