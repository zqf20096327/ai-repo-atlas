# shihabshahrier/freelm

⭐ 40 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/shihabshahrier/freelm) · [官网](https://shahriarlabs.com/products/freelm/) · 个人维护

**为开发者聚合多家免费 LLM 服务的 OpenAI 兼容客户端与本地端点**

freelm 将 Google Gemini、Groq、OpenRouter、Cloudflare、NVIDIA NIM 等九家服务的免费额度聚合为一个 OpenAI 兼容客户端（Python/Node 库）和本地 /v1 端点（freelm serve）。机制上支持在限流、故障与下线模型间自动切换提供方、密钥轮换、慢提供方竞争，并可发现当前免费模型。无中继服务器，密钥直接发往各提供方；Python 单一运行时依赖，Node 零依赖。提供 Claude Code 与 Codex CLI 的本地重定向命令，并声明与 Anthropic、OpenAI 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九家免费提供方聚合为单一 OpenAI 兼容接口，支持自动 failover 与密钥轮换
- freelm serve 提供本地 /v1 端点，兼容 Messages API 与 Responses API
- freelm claude / freelm codex 以环境变量方式重定向 Claude Code 与 Codex CLI，不写入其配置
- 提供 freelm doctor 密钥诊断与无密钥时的公共端点回退

## 适用场景

- 用免费额度在 Python/Node 代码中调用 LLM 并自动切换提供方
- 让 Claude Code 或 Codex CLI 使用自己的免费密钥运行
- 为 LangChain、Aider、Open WebUI 等兼容 OpenAI 接口的工具提供本地端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Cohere, Requesty and Kilo into one OpenAI-compatible LLM — in your Python or TypeScript code, or as a local `/v1` e
> L12: A free-only, lightweight alternative to LiteLLM or an OpenRouter account: it rotates your keys, falls back across
> L61: `freelm serve` runs the same router as a local OpenAI-compatible API — streaming, tool calls and failover included:

## 星数曲线

```mermaid
xychart-beta
    title "shihabshahrier/freelm 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 22 --> 41
    line [23, 24, 25, 26, 29, 28, 31, 32, 34, 37, 38, 39, 40, 40]
```

2026-11-21 23 → 2026-12-20 40（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e12d039520f2` · [字段定义](../../DATASET.md)*
