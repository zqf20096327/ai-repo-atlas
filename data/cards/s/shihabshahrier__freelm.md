# shihabshahrier/freelm

⭐ 41 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/shihabshahrier/freelm) · [官网](https://shahriarlabs.com/products/freelm/) · 个人维护

**为开发者聚合免费 LLM 密钥并本地暴露 OpenAI 兼容接口的网关库**

以 Python/Node 库与 CLI 形式提供：将 Google Gemini、Groq、OpenRouter、Cloudflare、NIM、Z.ai、Cohere、Requesty、Kilo 等免费层密钥聚合成一个 OpenAI 兼容客户端和本地 /v1 端点，支持限速/故障/退役模型时的跨提供方回退、密钥轮换、慢提供方竞速与当日免费模型发现。无中继与控制台，密钥直达提供方；Python 单一运行时依赖，Node 零依赖；无密钥时 CLI 回退到公共免密端点。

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

- 跨提供方回退、密钥轮换与慢提供方竞速（挂起约 6 秒即切换）
- freelm serve 提供本地 OpenAI 兼容 /v1 端点，含流式、工具调用与 Anthropic Messages / OpenAI Responses 格式
- freelm claude / freelm codex 一条命令让 Claude Code 与 Codex CLI 使用免费密钥，不写入其配置
- freelm doctor 逐密钥发小请求并诊断问题；无密钥时可回退免密公共端点

## 适用场景

- 用免费层密钥在 Python/TypeScript 代码中调用多个 LLM 并自动跨提供方切换
- 让 Claude Code 或 Codex CLI 跑在免费模型上
- 为 Aider、Cline、Open WebUI 等 OpenAI 兼容工具提供统一本地端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Cohere, Requesty and Kilo into one OpenAI-compatible LLM — in your Python or TypeScript code, or as a local `/v1` e
> L12: A free-only, lightweight alternative to LiteLLM or an OpenRouter account: it rotates your keys, falls back across
> L61: `freelm serve` runs the same router as a local OpenAI-compatible API — streaming, tool calls and failover included:

## 星数曲线

```mermaid
xychart-beta
    title "shihabshahrier/freelm 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 24 --> 42
    line [25, 26, 29, 28, 31, 32, 34, 37, 38, 39, 40, 41]
```

2026-11-24 25 → 2026-12-23 41（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `54826e678e6f` · [字段定义](../../DATASET.md)*
