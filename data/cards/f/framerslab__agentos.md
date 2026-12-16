# framerslab/agentos

⭐ 696 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/framerslab/agentos) · [官网](https://docs.agentos.sh) · 组织维护

**TypeScript AI agent 运行时：持久记忆、多智能体编排与运行时工具锻造**

面向开发者的开源 TypeScript agent 框架，提供三层 API（agent()/agency()/AgentOS.create()）。核心机制包括认知记忆（遗忘曲线衰减、混合检索、Stacked GraphRAG、本地重排序）、HEXACO 人格与 SOUL.md 工作区、7 种多智能体编排策略，以及在 QuickJS WASM 沙箱中运行时锻造工具并导出 SKILL.md。另含守卫包、语音/电话、频道适配、OpenTelemetry 追踪。需 Node.js 22+，通过 npm 安装，依赖外部 LLM provider 的 API key。附可复现基准 harness agentos-bench。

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

- 15 个 LLM provider 经统一 API 接入，含多 key 池与默认 prompt 缓存、自动回退
- 认知记忆系统：Ebbinghaus 衰减、实体图、Stacked GraphRAG、本地重排序
- QuickJS WASM 运行时工具锻造，agent 自行编写、测试并导出 SKILL.md 技能
- 7 种多智能体编排策略（sequential/debate/review-loop 等）与 workflow DAG

## 适用场景

- 构建跨会话持久记忆的对话 agent 或虚拟角色
- 编排多 agent 团队协作完成带审批门的任务
- 让 agent 在运行时自行生成并验证工具能力
- 为 agent 应用接入语音、电话与多渠道消息

## 场景标签

`Agent 框架` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source TypeScript runtime for AI agents that remember across sessions, adapt personality and mood, orchestrat
> L84: |**15 LLM Providers**|OpenAI, Anthropic, Gemini, Groq, Ollama, OpenRouter, Requesty, Opper, LiteLLM, Together, Mist

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/agentos 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16"]
    y-axis "stars" 689 --> 697
    line [690, 691, 693, 692, 693, 694, 695, 696, 696]
```

2026-11-17 690 → 2026-12-16 696（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e5661151adfb` · [字段定义](../../DATASET.md)*
