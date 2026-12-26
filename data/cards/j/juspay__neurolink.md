# juspay/neurolink

⭐ 184 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/juspay/neurolink) · [官网](https://neurolink.ink) · 组织维护

**TypeScript AI 统一接口层：一个 API 接入多家模型与决策模型**

Juspay 从生产系统抽取的 TypeScript SDK 与 CLI，为应用提供统一的 LLM 接入层：generate/stream 产出文本，decide 产出带概率的 boolean/choice/score 校准判定（由 TypeSafe Jev、Laya、XOR 等专用决策模型驱动）。内置 64 模型注册表与路由、上下文压缩、MCP 工具接入、TTS/STT 语音、RAG 与记忆，所有 AI 优化在未配置 key 时 fail-open。企业特性含 Redis 记忆与多提供商 failover。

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

- 三种推理类型：generate/stream 文本与 decide 校准判定（boolean/choice/score）
- 统一接入多家提供商，单参数切换，含 Ollama/LM Studio/llama.cpp 本地运行时
- MCP 支持 stdio/HTTP/SSE/WebSocket 全部 4 种传输
- fail-open 设计：无 key 时行为与不启用该功能完全一致

## 适用场景

- 用一个统一接口接入多家 LLM 并随时切换提供商
- 为工单分诊、内容初审、排序队列等批处理场景做低成本校准判定
- 在调用文本模型前做模型路由/门槛决策以控制成本
- 通过 MCP 工具服务器为应用扩展工具能力

## 场景标签

`模型网关` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L27: **NeuroLink is the pipe layer of an AI nervous system.** Providers — OpenAI, Anthropic, Google, AWS, Azure, Mistral
> L29: Extracted from production systems at Juspay, NeuroLink provides a practical, TypeScript-first way to plug any appli
> L31: **Why NeuroLink?** Three genuine inference types, not one dressed up three ways — `generate` and `stream` produce t

## 星数曲线

```mermaid
xychart-beta
    title "juspay/neurolink 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 166 --> 186
    line [167, 168, 169, 170, 171, 172, 177, 183, 184, 185, 183, 183]
```

2026-11-27 167 → 2026-12-26 183（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c431d912721d` · [字段定义](../../DATASET.md)*
