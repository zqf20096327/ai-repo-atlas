# Devansh-365/freellm

⭐ 95 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Devansh-365/freellm) · [官网](https://freellms.vercel.app) · 个人维护

**自托管 OpenAI 兼容网关：聚合 10 家免费 LLM 供应商自动切换**

以 TypeScript 编写的自托管 API 网关，将 Groq、Gemini、NVIDIA NIM、Cloudflare Workers AI、Amazon Nova、OpenRouter、Z.ai、Requesty、Kilo Gateway 与本地 Ollama 聚合到单个 OpenAI 兼容端点。核心机制包括限流/故障时的自动 failover、多密钥轮换、响应缓存、熔断器、三个策略型 meta-model（free/free-fast/free-smart）以及实时仪表盘。面向不想为开发期 LLM 调用付费的开发者；各供应商免费额度条款与隐私限制由用户自行确认。提供 Docker 镜像、Railway/Render 一键部署与源码运行三种方式。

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

- OpenAI SDK 兼容：改 base URL 即可接入，支持 Python 与 TypeScript 客户端
- 自动 failover 与熔断器：限流或宕机的供应商被跳过，路由原因写入响应头
- 多密钥轮换、虚拟子密钥、每用户限流与浏览器安全令牌
- 响应缓存（SHA-256 键 + LRU + TTL）与 24h 令牌预算追踪仪表盘

## 适用场景

- 开发迭代期零成本调用多家免费 LLM，避免 429 限流中断
- 为自建应用暴露网关并给终端用户分配限流子密钥
- 静态站点通过短签名令牌直接调用，无需自建鉴权后端
- 敏感场景下启用隐私路由，跳过会用提示词训练的供应商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: FreeLLM is an OpenAI-compatible gateway that routes across Groq, Gemini, NVIDIA NIM, Cloudflare Workers AI, Amazon 
> L19: Drop-in for any OpenAI SDK. Swap the base URL. Keep your code.
> L50: - **Drop-in OpenAI SDK.** Swap your base URL. Keep your code.

## 星数曲线

```mermaid
xychart-beta
    title "Devansh-365/freellm 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 70 --> 97
    line [72, 73, 75, 78, 79, 80, 82, 84, 86, 87, 88, 89, 88, 89, 92, 94, 95, 95]
```

2026-11-18 72 → 2026-12-17 95（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `131971e5807d` · [字段定义](../../DATASET.md)*
