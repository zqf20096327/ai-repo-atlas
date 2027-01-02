# AryanPatelx/free-model-aggregator

⭐ 34 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AryanPatelx/free-model-aggregator) · [官网](https://aryanpatelx.github.io/free-model-aggregator/) · 个人维护

**面向开发者的免费 LLM 本地故障转移代理与免费模型目录**

Node.js 24 零依赖的本地回环代理（默认 127.0.0.1:4141），将 OpenAI 与 Anthropic 两种 API 格式互译，跨 7 个本地与免费层服务商自动故障转移（429/5xx/超时时冷却、熔断半开恢复、可选流式投机 hedging、EWMA 延迟路由）。配套每日更新的免费模型与额度目录、fma.json 配置生成器与离线浏览器工作台。面向 Cursor、Cline、OpenCode、Claude Code 等编码工具用户。MIT 许可，需 Node.js 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一本地端点同时支持 OpenAI 与 Anthropic 格式及 SSE 流式、工具调用、vision
- 自动冷却/熔断/投机 hedging 与 TTFT EWMA 路由策略
- 每日更新的免费模型与额度目录（101 Offers · 71 Providers）
- 零依赖、零遥测、fma.json 拒绝明文密钥

## 适用场景

- 为 Cursor/Cline/Claude Code 提供统一的本地 API 端点
- 免费层额度用尽时自动切换到下一个可用模型
- 将本地 Ollama/LM Studio 与远程免费层服务商混合编排

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L22: - **One local endpoint** (`127.0.0.1:4141`) speaking **both OpenAI and Anthropic wires** — streaming SSE, tool call
> L23: - **Automatic cooldown, circuit breaker & hedging** — when Provider 1 returns `429`/`5xx`, times out, or fails befo
> L71: |`openrouter`|Remote|OpenAI|`OPENROUTER_API_KEY`|openrouter.ai/keys|Enforces `:free` slug and numeric zero pricing|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9ac5682e897d` · [字段定义](../../DATASET.md)*
