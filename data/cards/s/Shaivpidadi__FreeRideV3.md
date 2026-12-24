# Shaivpidadi/FreeRideV3

⭐ 62 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Shaivpidadi/FreeRideV3) · [官网](https://free-ride.xyz) · 个人维护

**聚合多家免费额度的本地 OpenAI 兼容网关，带自动故障转移**

在本地运行的推理网关，监听 127.0.0.1:11343，把请求路由到 OpenRouter、Gemini、Groq、NVIDIA NIM、Cloudflare Workers AI、HuggingFace、本地 Ollama 等免费额度提供商，并在限流或出错时自动 failover。同时原生提供 OpenAI chat/completions、Anthropic /v1/messages、OpenAI Responses、Gemini generateContent 等线协议，可让 Aider、Continue.dev、LangChain 或大厂 CLI 无改动接入；密钥只存本机，以 pip 安装，支持 macOS/Linux/Windows。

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

- 本地 OpenAI 兼容端点，同时服务 Anthropic、Responses、Gemini、fx gateway 线协议与 embeddings
- 每个请求携带 fallback ladder，密钥级/模型级/配额级失败分别处理，流式响应中完成故障转移
- 路由预设 freeride/coding、fast、quality、free/auto，按健康度与流行度选每家最佳模型
- freeride run 可包装 Claude Code、Codex、Gemini CLI，免各厂商登录

## 适用场景

- 给已有编码 agent 指一个免费的多厂商推理端点
- 多个免费 API key 轮换并在限流时自动切换
- 让只支持 OpenAI 协议的工具调用 Anthropic 或 Gemini 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: FreeRide routes requests across free-tier providers — **OpenRouter, Google Gemini, Ollama Cloud, Z.ai, Groq, NVIDIA 
> L33: A local, OpenAI-compatible endpoint on `localhost:11343` that any agent, SDK, or script can point at — Aider, Conti
> L45: It also natively serves the **Anthropic** (`/v1/messages`), **OpenAI Responses** (`/v1/responses`), **Gemini** (`:g

## 星数曲线

```mermaid
xychart-beta
    title "Shaivpidadi/FreeRideV3 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-09", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 55 --> 63
    line [56, 57, 58, 59, 60, 61, 62, 62]
```

2026-11-25 56 → 2026-12-24 62（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b6dcbea50dd9` · [字段定义](../../DATASET.md)*
