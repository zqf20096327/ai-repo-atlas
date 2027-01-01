# arshiaxbt/wireseal

⭐ 28 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/arshiaxbt/wireseal) · [官网](https://wireseal.dev) · 个人维护

**为开发者聚合免费 AI 额度并输出密码学回执的 API 网关**

面向开发者的 AI API 网关：将 6 个零卡 OAuth 免费供应商与 BYOK 密钥聚合到统一的 OpenAI、Anthropic、Responses、MCP 与多模态端点之后，提供 402/429 自动故障转移、作用域密钥管理。安全机制包括 RAM 内 :redact 密钥清除、fail-closed :zdr、Anti-StealC 工具防火墙，以及离线可验证的 Ed25519 回执与 RFC 6962 C2SP Merkle 日志。SDK/CLI 为 Apache-2.0，服务端为 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 6 个零卡 OAuth 免费供应商与最多 100 个 BYOK 槽位，自动 402/429 故障转移
- 每条响应附带离线可验证的 Ed25519 回执与 RFC 6962 C2SP Merkle 证明
- :redact 密钥清除、:zdr 零数据保留、Anti-StealC 工具防火墙
- Docker/GHCR、Node/Bun、Cloudflare Workers Free 多途径自托管

## 适用场景

- 把多个免费 AI 供应商额度合并到单个端点避免每日限额中断
- 接入免费代理时验证响应确实来自声明的上游模型
- 为 PR 自动代码审查接入带密钥清除与回执校验的 GitHub Action

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Stack recurring zero-card <code>$0.00</code> free AI tiers across 6 1-Click OAuth providers and BYOK into one OpenA
> L147:     Client["Client / Agent<br/>@wireseal/sdk · AI SDK · Python · CLI · MCP"] -->|"OpenAI / Anthropic / MCP"| Gatew
> L154: Wireseal uses a Day-1 **Hybrid Open-Core** split so teams can embed SDKs, providers, and cryptographic verificatio

## 星数曲线

```mermaid
xychart-beta
    title "arshiaxbt/wireseal 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 30
    line [3, 6, 11, 18, 28]
```

2026-12-26 3 → 2027-01-01 28（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dc83912d391e` · [字段定义](../../DATASET.md)*
