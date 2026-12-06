# maximem-ai/maximem_synap_sdk

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/maximem-ai/maximem_synap_sdk) · [官网](https://www.maximem.ai/synap) · 组织维护

**为生产级 AI agent 提供跨会话持久记忆与上下文管理的 SDK**

开源（Apache 2.0）的 SDK 层：提供 Python 3.11+ 与 Node 20+ 客户端、24 个 agent 框架集成包及 MCP 服务器适配器。记忆引擎本体托管在 Synap Cloud 运行，本地无服务进程，使用需 API key；免费计划含每月 12,500 credits。机制包括预测式预取上下文、跨会话实体解析、时间衰减打分、撤回/矛盾处理与 client→customer→user→conversation 四级多租户作用域。附开源评测 harness，可复现 LongMemEval/LoCoMo 结果并对 Mem0、Zep、Supermemory 并行运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python + JS SDK 与 24 个框架集成包（LangChain/CrewAI/LlamaIndex 等）
- MCP 服务器以 4 个工具向 n8n 等 no-code agent 开放记忆能力
- 四级多租户记忆作用域，单次 fetch 并行合并
- 开源评测 harness 发布全部 500 题答案与判定，支持复现

## 适用场景

- 给跨多轮会话的 agent 添加持久记忆
- 为语音 AI agent 预取上下文以降低等待
- B2B 多租户场景下按公司/用户隔离记忆
- 自行复现并对比各家记忆产品的基准分数

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: ## The memory layer for production AI agents
> L23:  LangChain · LangGraph · LlamaIndex · CrewAI · AutoGen · Haystack · Google ADK · OpenAI Agents · Semantic Kernel · 
> L92: The SDK connects to the hosted Synap cloud service, so you'll need an API key. There's no local server to run: memo

## 星数曲线

```mermaid
xychart-beta
    title "maximem-ai/maximem_synap_sdk 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-26", "2026-12-06"]
    y-axis "stars" 76 --> 84
    line [77, 79, 80, 81, 83, 83]
```

2026-11-06 77 → 2026-12-06 83（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c27ae8d7bd47` · [字段定义](../../DATASET.md)*
