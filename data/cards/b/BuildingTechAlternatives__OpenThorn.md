# BuildingTechAlternatives/OpenThorn

⭐ 31 · TypeScript · 推送 2026-10-31 · [GitHub](https://github.com/BuildingTechAlternatives/OpenThorn) · [官网](https://www.openthorn.app) · 个人维护

**BYOK AI 建站工具：用自有 API key 生成并部署完整网站**

浏览器内的 BYOK AI 应用构建器：用自然语言描述需求，AI agent 生成完整代码，经 esbuild-wasm 在浏览器中实时预览，并可一键部署到 Cloudflare Pages。平台本身免费，用户自带 12 家提供商的 API key，按原始 token 费率直接向提供商付费，无订阅与加价。代码可随时完整导出；多提供商限流时自动切换。自托管需 Node.js 20+、Supabase、Cloudflare 与 Vercel 项目。README 声明项目已延续为 NixSite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 家 AI 提供商接入，含本地 Ollama
- esbuild-wasm 浏览器内实时预览，无服务端构建等待
- 生成代码随时完整导出，无付费墙
- AES-256-GCM 加密存储 API key，多提供商自动降级切换

## 适用场景

- 用自有 API key 以按量付费方式生成网站
- 想完整拥有并导出 AI 生成的源代码
- 搭配免费额度或本地 Ollama 以零成本搭建站点

## 场景标签

`代码生成` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L11: OpenThorn is a BYOK (bring-your-own-key) AI app builder. Describe what you want in plain language; the AI agent wri
> L27: - **12 AI providers** — OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, Groq, xAI, Perplexity, OpenRouter, Oll

## 星数曲线

```mermaid
xychart-beta
    title "BuildingTechAlternatives/OpenThorn 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-25 30 → 2026-12-24 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `655428d3ead3` · [字段定义](../../DATASET.md)*
