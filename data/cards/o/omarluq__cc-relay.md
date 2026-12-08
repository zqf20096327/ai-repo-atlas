# omarluq/cc-relay

⭐ 105 · Go · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/omarluq/cc-relay) · [官网](https://cc-relay.ai) · 个人维护

**面向 Claude Code 的多供应商 LLM API 网关**

用 Go 编写的 LLM API 网关，部署在 Claude Code 与多个上游供应商之间：将多个 Anthropic API key 池化以共享速率限制，按任务把简单请求路由到轻量模型，在供应商之间自动故障转移，并可接入企业 Bedrock/Azure/Vertex 与个人 API key 并存。支持 Moonshot (Kimi)、MiniMax、Z.AI、Ollama 等 Anthropic 兼容供应商。以单个二进制分发（Download 徽章），许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个 Anthropic API key 的速率限制池化
- 按任务将请求路由到轻量模型以节省费用
- 供应商之间自动故障转移
- 支持企业 Bedrock/Azure/Vertex 与个人 API key 并用

## 适用场景

- 在 Claude Code 中同时使用多个 Anthropic API key
- 把简单子任务路由到更便宜的模型
- 在企业云上模型凭据与个人 API key 之间自动切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20:  Claude Code connects to one provider at a time. But what if you want to:
> L28:  cc-relay makes all of this possible.

## 星数曲线

```mermaid
xychart-beta
    title "omarluq/cc-relay 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-08"]
    y-axis "stars" 98 --> 106
    line [99, 100, 101, 102, 103, 104, 105, 105]
```

2026-11-08 99 → 2026-12-08 105（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7d27923a213a` · [字段定义](../../DATASET.md)*
