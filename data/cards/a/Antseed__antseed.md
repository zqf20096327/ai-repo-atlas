# Antseed/antseed

⭐ 243 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Antseed/antseed) · [官网](https://antseed.com) · 组织维护

**P2P 去中心化 LLM 推理交易网络：供给方与购买方撮合**

Antseed 是一个开放的推理网络：供给方运行 provider 插件接入上游 LLM API（Anthropic、OpenAI 兼容 API、本地 Ollama）并在 DHT 网络上广播容量；购买方运行 router 插件发现供给方、按价格/延迟/声誉打分，通过本地 HTTP 端点代理请求，可 drop-in 替换 ANTHROPIC_BASE_URL 或 OPENAI_BASE_URL。支付采用链上 USDC（Base/Arbitrum），连接层为 BitTorrent DHT 发现加端到端加密 TCP/WebRTC。README 限定不得转售 API key 或订阅凭证，订阅类插件仅供本地测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DHT 发现 + 端到端加密 TCP/WebRTC 的 P2P 架构
- router 插件按价格/延迟/声誉对供给方打分并代理请求
- drop-in 替换 ANTHROPIC_BASE_URL / OPENAI_BASE_URL
- 内置 Prometheus 兼容指标导出（seller/buyer 角色）

## 适用场景

- 将自有 LLM API 容量接入网络并按请求计价售卖
- 为应用配置一个跨多供给方比价的推理接入端点
- 搭建带差异化技能/agent 工作流的 AI 服务
- 通过 Prometheus 监控网络中买卖两侧的运行指标

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Providers** run a provider plugin that connects to an upstream LLM API (Anthropic, OpenAI-compatible APIs, local 
> L13: **Buyers** run a router plugin that discovers providers, scores them on price/latency/reputation, and proxies reque

## 星数曲线

```mermaid
xychart-beta
    title "Antseed/antseed 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 182 --> 248
    line [187, 191, 193, 195, 196, 199, 203, 206, 208, 209, 211, 214, 215, 216, 215, 219, 220, 221, 222, 224, 226, 234, 236, 243]
```

2026-12-03 187 → 2027-01-01 243（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `59f302c6cb5d` · [字段定义](../../DATASET.md)*
