# shenald-dev/one-api

⭐ 36 · JavaScript · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/shenald-dev/one-api) · [官网](https://shenald-portfolio.vercel.app) · 个人维护

**面向开发者的多上游 LLM 网关：统一 OpenAI 兼容 API**

单二进制/边缘部署的 LLM 网关与分布式 Agent 运行时：将 20+ 上游（OpenAI、Anthropic、Gemini、DeepSeek、Groq、Ollama 等）聚合到一个 OpenAI 兼容端点，提供自适应 bandit 路由、SimHash LSH 语义缓存、虚拟密钥（模型白名单、限流、USD 预算）、流式 DLP 脱敏、MCP 与 A2A 协议支持、链路录制与 OpenTelemetry 导出。零强制密钥即可启动，含本地 fallback。通过 npx、npm 脚本或 docker 运行，License 为 GPLv3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 OpenAI 兼容端点接入 OpenAI/Anthropic/Gemini/DeepSeek/Groq/Ollama 等上游
- 自适应 bandit 路由（fast/smart/reasoning 分层）与 TTFT 触发的 hedge 备援请求
- SimHash LSH 两级缓存、虚拟密钥限流与 USD 预算、流式 SSE 秘密脱敏
- MCP 2025-11-25（stdio 与 Streamable HTTP）与 Agent2Agent (A2A) 协议支持

## 适用场景

- 用一套 OpenAI SDK 调用多家模型供应商并按 fastest/cheapest 等策略路由
- 为团队分发带模型白名单与用量预算的虚拟 API 密钥
- 在流式响应中对密钥/PII 做脱敏并记录可回放的请求 trace
- 把网关作为 MCP 服务器接入 Claude Desktop 或 Cursor

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Zero-bloat Edge LLM Gateway &amp; Distributed Agent Runtime
> L5:  Route OpenAI, Anthropic, Gemini, DeepSeek, Groq, Mistral, xAI, Perplexity, Together, and Ollama behind one OpenAI-c
> L174: |`/v1/chat/completions`|`POST`|OpenAI-compatible completions, SSE, `tools`, `response_format`, routing & hedging|

## 星数曲线

```mermaid
xychart-beta
    title "shenald-dev/one-api 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-17", "2026-12-19"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 34, 35, 36, 36]
```

2026-11-20 30 → 2026-12-19 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c7323a6b85c5` · [字段定义](../../DATASET.md)*
