# Devansh-365/freellm

⭐ 86 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Devansh-365/freellm) · [官网](https://freellms.vercel.app) · 个人维护

**面向开发者的 OpenAI 兼容免费 LLM 网关，聚合 8 家提供商自动切换**

TypeScript 编写的 API 网关，以 OpenAI 兼容端点聚合 Groq、Gemini、Mistral、Cerebras、NVIDIA NIM、Cloudflare Workers AI、GitHub Models 与本地 Ollama 共 32+ 模型，全部运行于免费额度。核心机制包括自动故障转移、熔断器、多密钥轮换、响应缓存、三个元模型路由策略（free/free-fast/free-smart）、虚拟子密钥与按用户限流、隐私策略路由，并附实时仪表盘。可通过 Docker 或源码运行，支持 Railway/Render 一键部署。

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

- OpenAI SDK 兼容端点，替换 base URL 即接入
- 自动故障转移与熔断，多密钥轮换叠加免费 RPM
- 三个元模型：free/free-fast/free-smart 路由策略
- 虚拟子密钥、按用户限流与浏览器短时令牌

## 适用场景

- 零成本测试和迭代提示词
- 为个人项目向访客安全开放 LLM 端点
- 在静态网站嵌入聊天机器人而无需自建鉴权后端
- 统一多家免费 API 的速率限制与切换逻辑

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: FreeLLM is an OpenAI-compatible gateway that routes across Groq, Gemini, Mistral, Cerebras, NVIDIA NIM, Cloudflare 
> L50: - **Drop-in OpenAI SDK.** Swap your base URL. Keep your code.

## 星数曲线

```mermaid
xychart-beta
    title "Devansh-365/freellm 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 64 --> 88
    line [68, 66, 71, 72, 73, 75, 78, 79, 80, 82, 84, 86]
```

2026-11-02 68 → 2026-12-05 86（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5b6b1ef6f50a` · [字段定义](../../DATASET.md)*
