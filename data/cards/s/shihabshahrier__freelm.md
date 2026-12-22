# shihabshahrier/freelm

⭐ 40 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/shihabshahrier/freelm) · [官网](https://shahriarlabs.com/products/freelm/) · 个人维护

**面向 Python/Node 开发者的免费 LLM API 聚合路由库**

将多家 LLM 服务的免费额度封装为单一 OpenAI 兼容客户端，提供 Python 库、CLI 与本地 `/v1` 端点三种使用方式；内置密钥轮换、跨提供商故障转移、慢速提供商竞争替换与免费模型发现。无需中继服务器，密钥直接发往各提供商；无密钥时可回退到免密钥公共端点。通过 `freelm claude` / `freelm codex` 可在免费模型上运行 Claude Code 与 Codex CLI，另提供 Docker 镜像。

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

- 单一 OpenAI 兼容客户端覆盖 Gemini、Groq、OpenRouter、Cohere 等免费额度
- 密钥轮换与跨提供商故障转移（限流、宕机、模型下线）
- `freelm serve` 提供本地 OpenAI/Anthropic/Responses 格式端点
- 一条命令在免费模型上启动 Claude Code 与 Codex CLI，不写入其配置

## 适用场景

- 用免费 API key 在 Python/TypeScript 代码中调用 LLM
- 为 Aider、Continue、Cline 等 OpenAI 兼容工具提供本地端点
- 在免费模型上运行 Claude Code 或 Codex CLI
- 无任何 key 时通过免密钥公共端点试用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **freelm turns the free tiers of Google Gemini, Groq, OpenRouter, Cloudflare Workers AI, NVIDIA NIM, Z.ai,
> L61: `freelm serve` runs the same router as a local OpenAI-compatible API — streaming, tool calls and failover included:

## 星数曲线

```mermaid
xychart-beta
    title "shihabshahrier/freelm 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 24 --> 41
    line [25, 26, 29, 28, 31, 32, 34, 37, 38, 39, 40, 40]
```

2026-11-23 25 → 2026-12-22 40（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a061ddb9ddf6` · [字段定义](../../DATASET.md)*
