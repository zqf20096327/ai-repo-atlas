# shihabshahrier/freelm

⭐ 41 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/shihabshahrier/freelm) · [官网](https://shahriarlabs.com/products/freelm/) · 个人维护

**面向 Python/Node 开发者的免费 LLM API 聚合网关与客户端库**

将多家免费额度的 LLM 服务（Gemini、Groq、OpenRouter、Cloudflare、NVIDIA NIM、Z.ai、Cohere、Requesty、Kilo）封装为一个 OpenAI 兼容接口：提供 Python/TypeScript 库、本地 /v1 端点（freelm serve）与 CLI。关键机制包括多 provider 自动回退、key 轮换、慢 provider 竞速、按日发现可用免费模型，并提供 freelm doctor 逐 key 诊断、freelm claude/freelm codex 一键将 Claude Code 与 Codex CLI 指向免费模型。无中继服务器，key 直连各 provider；无 key 时 CLI 回退到匿名公共端点，额度低且可能记录提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容客户端与本地 /v1 端点，支持流式与工具调用
- 跨 provider 的限速/故障/下线模型自动回退与 key 轮换
- freelm claude / freelm codex 一键在免费模型上运行 Claude Code 与 Codex CLI，不写入其配置
- freelm doctor 逐 key 发送测试请求并给出修复提示

## 适用场景

- 用免费额度在 Python 或 Node 代码中调用多家 LLM
- 为任意 OpenAI 兼容工具（Aider、Continue、n8n 等）提供本地统一端点
- 让 Claude Code / Codex CLI 通过免费 key 运行
- 管理多个免费 key 并自动绕过限速与故障 provider

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **freelm turns the free tiers of Google Gemini, Groq, OpenRouter, Cloudflare Workers AI, NVIDIA NIM, Z.ai,
> L12: A free-only, lightweight alternative to LiteLLM or an OpenRouter account: it rotates your keys, falls back across
> L61: `freelm serve` runs the same router as a local OpenAI-compatible API — streaming, tool calls and failover included:

## 星数曲线

```mermaid
xychart-beta
    title "shihabshahrier/freelm 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 25 --> 42
    line [26, 29, 28, 31, 32, 34, 37, 38, 39, 40, 41, 41]
```

2026-11-25 26 → 2026-12-24 41（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d8a83ad97d59` · [字段定义](../../DATASET.md)*
