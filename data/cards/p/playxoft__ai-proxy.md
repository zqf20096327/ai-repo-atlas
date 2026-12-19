# playxoft/ai-proxy

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-11-05 · [GitHub](https://github.com/playxoft/ai-proxy) · [官网](https://ai-proxy.playxoft.com) · 组织维护

**部署在 Cloudflare Workers 的 AI API 代理网关**

运行在 Cloudflare Workers 上的 API 代理，面向 OpenAI、Anthropic、Gemini 三家 API。应用保留官方 SDK，仅改 base URL 与密钥；代理持有 provider 密钥，从 provider 可服务的区域发起调用，单区失败后向另一区重试，并为每个应用提供独立 key、模型列表、速率限制、月度预算、用量日志与告警。由路由器加五个固定区域的 Worker 组成，附 dashboard、公开文档与站点；自托管需 Workers Paid、域名与 Neon 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一码六 Worker：路由器加五个固定区域，按用户国家选最近区域并一次故障转移
- 原生透传三家 API，另提供统一 OpenAI 风格端点 /api/v1
- 每项目级 key/BYOK、模型白名单、速率限制、月度预算与 Telegram/Discord/Slack 告警
- 密钥以 SHA-256 哈希存储，provider 密钥用 AES-GCM 加密

## 适用场景

- 在 provider 不服务的地区（如中国大陆/香港）转发 AI API 调用
- 为多个应用统一管理代理密钥、限额与用量审计
- 跨区域容错部署 AI API 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A proxy on Cloudflare Workers for the OpenAI, Anthropic and Gemini APIs. Your
> L21: Worker to one cloud region. So the proxy is a small router plus five Workers
> L44:  your own key (BYOK), a model allowlist, regions, a rate limit, a monthly

## 星数曲线

```mermaid
xychart-beta
    title "playxoft/ai-proxy 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `517578f224d4` · [字段定义](../../DATASET.md)*
