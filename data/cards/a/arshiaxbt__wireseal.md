# arshiaxbt/wireseal

⭐ 39 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/arshiaxbt/wireseal) · [官网](https://wireseal.dev) · 个人维护

**开发者聚合免费 AI 额度与 BYOK 的 API 网关**

面向开发者的 AI API 网关：将 1-Click OAuth 免费供应商、零注册池与最多 100 个 BYOK 密钥聚合在一个 wsl_live_ 密钥之后，统一暴露 OpenAI、Anthropic、Responses、MCP 与多模态端点，配合 402/429 自动 failover。安全机制包括 RAM 内 :redact 密钥脱敏、fail-closed :zdr、Anti-StealC 工具调用防火墙、Ed25519 回执与 RFC 6962 C2SP Merkle 透明日志，BYOK 零加价。SDK/CLI 以 Apache-2.0 发布，服务器与门户为 AGPL-3.0-only，支持 Docker/Railway/Cloudflare 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合多个免费供应商与 BYOK 密钥，402/429 自动 failover
- Ed25519 回执与 RFC 6962 C2SP Merkle 透明日志，本地可验证
- :redact RAM 内密钥脱敏、fail-closed :zdr、Anti-StealC 防火墙
- TypeScript/Python SDK、CLI、Vercel AI SDK provider 与 GitHub Action

## 适用场景

- 把多个免费 AI 额度堆叠起来避免单家配额中断
- 为自托管网关生成可密码学验证的推理回执
- 在 PR 流程中运行带脱敏的自动代码审查
- 为编码 IDE 自动配置接入网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Stack recurring zero-card <code>$0.00</code> free AI tiers across 1-Click OAuth providers and BYOK into one OpenAI,
> L58: |Capability|**Wireseal**|OpenRouter|Cloudflare AI GW / Portkey|LiteLLM|
> L184:     Client["Client / Agent<br/>@wireseal/sdk · AI SDK · Python · CLI · MCP"] -->|"OpenAI / Anthropic / MCP"| Gatew

## 星数曲线

```mermaid
xychart-beta
    title "arshiaxbt/wireseal 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 30
    line [3, 6, 11, 18, 28, 28]
```

2026-12-26 3 → 2027-01-02 28（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `546bc8a16cd1` · [字段定义](../../DATASET.md)*
