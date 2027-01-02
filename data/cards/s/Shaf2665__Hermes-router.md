# Shaf2665/Hermes-router

⭐ 135 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Shaf2665/Hermes-router) · [官网](https://hermes-router.vercel.app) · 个人维护

**面向开发者的多提供商 LLM 路由代理：故障转移与免费额度拼接**

位于应用与 AI 提供商池之间的路由器：实现 OpenAI 兼容的 chat/embeddings/models 端点与 Anthropic Messages 端点，客户端改 base URL 与 API key 即可接入。核心机制包括凭据池轮询与限速冷却、按请求难度与模型能力评分选最便宜模型的智能路由、提供商故障转移与熔断、响应缓存（含可选语义缓存）、按 key 预算与限速、Web 仪表盘与 Prometheus 指标。要求 Python 3.10+ 及至少一个云提供商 key 或本地模型；所有配置项用尽时请求仍会失败。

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

- OpenAI 兼容端点 + Anthropic Messages，改 base URL 即可接入
- 自动 key 轮换、提供商故障转移与熔断器
- 本地模型（Ollama / LM Studio）接入并支持云回退
- Web 仪表盘、用量分析与成本追踪、VS Code 扩展

## 适用场景

- 把多个免费提供商额度拼接起来供应用持续调用
- 为本地 Ollama/LM Studio 模型配置云端回退
- 集中管理多个 API key 并按 key 设预算与限速
- 在 VS Code Copilot Chat 中将路由器作为模型使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Stretch free AI quotas across providers.** hermes-router sits between your app and a pool
> L13: It implements the commonly used OpenAI-compatible chat, embeddings, and models endpoints,
> L68: A single Python file (`router.py`) running a small Flask/Waitress server. One request

## 星数曲线

```mermaid
xychart-beta
    title "Shaf2665/Hermes-router 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 110 --> 136
    line [112, 113, 115, 122, 123, 126, 127, 128, 129, 132, 133, 134, 134]
```

2026-12-04 112 → 2027-01-02 134（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0657de767d1c` · [字段定义](../../DATASET.md)*
