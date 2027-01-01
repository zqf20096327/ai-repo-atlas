# Devansh-365/freellm

⭐ 103 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Devansh-365/freellm) · [官网](https://freellms.vercel.app) · 个人维护

**自托管的 OpenAI 兼容免费 LLM 网关，多服务商自动切换**

以 TypeScript 编写的自托管网关：把 Groq、Gemini、NVIDIA NIM、Cloudflare Workers AI、Amazon Nova、OpenRouter、Z.ai、Requesty、Kilo Gateway 与本地 Ollama 的免费额度聚合到一个 OpenAI 兼容端点，单个服务商限流或故障时自动路由到下一个。提供 free/free-fast/free-smart 三个元模型、多 key 轮换、响应缓存、熔断器、虚拟子密钥、浏览器安全令牌与实时仪表盘。各免费层附有配额与隐私限制（部分免费提示可能被用于训练），作者定位为个人或团队自托管使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 OpenAI 兼容端点接入 10 个服务商、30+ 模型，限流自动故障转移
- 三个元模型（free/free-fast/free-smart）按可用性、延迟或能力路由
- 多 key 轮换、熔断器、响应缓存（~23ms、零配额消耗）
- 虚拟子密钥、按用户限流与浏览器安全 HMAC 令牌

## 适用场景

- 不付费调用多家免费 LLM 服务商的 API
- 开发迭代中用响应缓存避免重复消耗配额
- 给应用终端用户暴露带限流的 LLM 网关
- 把本地 Ollama 作为免费兜底服务商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: FreeLLM is an OpenAI-compatible gateway that routes across Groq, Gemini, NVIDIA NIM, Cloudflare Workers AI, Amazon 
> L19: Drop-in for any OpenAI SDK. Swap the base URL. Keep your code.
> L99: > FreeLLM is self-hosted software for personal or team use with your own API keys. Deploying it puts it on infrastr

## 星数曲线

```mermaid
xychart-beta
    title "Devansh-365/freellm 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 80 --> 105
    line [82, 84, 86, 87, 88, 89, 88, 89, 92, 94, 95, 96, 97, 98, 99, 98, 99, 102, 103, 103]
```

2026-12-03 82 → 2027-01-01 103（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `acd99fc5f357` · [字段定义](../../DATASET.md)*
