# AryanPatelx/free-model-aggregator

⭐ 34 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AryanPatelx/free-model-aggregator) · [官网](https://aryanpatelx.github.io/free-model-aggregator/) · 个人维护

**本地回环代理：为免费 LLM 提供方做自动故障转移路由**

零依赖的 Node.js 24 回环代理（默认 127.0.0.1:4141），翻译 OpenAI 与 Anthropic 两种请求格式，在 7 个本地与免费档提供方之间按顺序或 EWMA 延迟策略自动故障转移，含冷却、熔断与可选流式对冲机制；配套每日更新的免费模型与额度目录网站、fma.json 零密钥配置生成、CLI 一次性调用与 JavaScript API。面向使用 Cursor、Cline、OpenCode、Claude Code 等工具并依赖免费额度额度的开发者。MIT 许可，默认仅绑定回环地址。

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

- 单端点同时支持 OpenAI 与 Anthropic wire（流式 SSE、tool calling、vision、离线 count_tokens）
- 429/5xx/超时自动冷却、半开熔断恢复、TTFT/延迟 EWMA 路由策略
- 零依赖、零遥测，fma.json 仅接受 keyEnv 引用拒绝明文密钥
- 每日自动更新的免费模型目录（101 Offers · 71 Providers）

## 适用场景

- 为 Cursor/Cline/Claude Code 配一个统一的本地模型端点
- 免费额度频繁 429 时自动切换到下一个可用提供方
- 混合本地 Ollama/LM Studio 与远程免费档模型统一调度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: Free Model Aggregator — Auto-failover router across 7 free LLM providers
> L22: - **One local endpoint** (`127.0.0.1:4141`) speaking **both OpenAI and Anthropic wires** — streaming SSE, tool call
> L23: - **Automatic cooldown, circuit breaker & hedging** — when Provider 1 returns `429`/`5xx`, times out, or fails befo

## 星数曲线

```mermaid
xychart-beta
    title "AryanPatelx/free-model-aggregator 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-28 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `11f9c993c10d` · [字段定义](../../DATASET.md)*
