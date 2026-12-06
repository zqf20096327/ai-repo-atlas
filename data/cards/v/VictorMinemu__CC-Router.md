# VictorMinemu/CC-Router

⭐ 47 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/VictorMinemu/CC-Router) · [官网](https://www.npmjs.com/package/ai-cc-router) · 个人维护

**多账号轮询代理网关：把 Claude/ChatGPT 订阅聚合为 OpenAI 兼容 API**

自托管的 API 网关，将多个 Claude Max 与 ChatGPT Plus/Pro 订阅通过 OAuth 令牌轮询聚合为一个 OpenAI 兼容端点（/v1/chat/completions、/v1/images/generations）。请求按 model 前缀路由到对应订阅账号，支持流式、工具调用、图像/PDF 输入、JSON schema、令牌自动刷新、429 限流感知与账号冷却、按服务签发 ccr_ 密钥与配额窗口，并提供 Web/终端仪表盘。提供 background/launchd/systemd/Docker Compose 等部署方式。README 明确提示其非官方性质且可能违反提供商条款。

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

- 2-20 个 Claude Max 账号间自动轮询与最低负载选择
- OpenRouter 风格 OpenAI 兼容 API：model 前缀决定路由到 Claude 或 ChatGPT/Codex 订阅
- ccr_ 密钥按 5 小时/7 天/30 天窗口计配额，密钥增删实时生效
- 限流感知：检测 429/529 后冷却账号并自动切换

## 适用场景

- Claude Code 重度使用中频繁触发单账号限流时轮询多账号
- 小型团队共享订阅降低每人使用成本
- 在共享服务器或 VPS 上为团队成员提供统一代理入口
- 为接受自定义 base_url 的 OpenAI SDK 客户端接入订阅账号

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4: CC-Router is a self-hosted, OpenRouter-style gateway: point any OpenAI SDK at it, pick `anthropic/...` or `openai/..
> L25: - **One API, two providers** — the `model` prefix picks the provider: `anthropic/*` runs on a Claude subscription, 
> L30: - **Round-robin token rotation** — distribute requests across 2-20 Claude Max accounts automatically

## 星数曲线

```mermaid
xychart-beta
    title "VictorMinemu/CC-Router 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-21", "2026-12-05", "2026-12-06"]
    y-axis "stars" 39 --> 48
    line [40, 43, 44, 45, 46, 47, 47]
```

2026-11-06 40 → 2026-12-06 47（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `796e2a755792` · [字段定义](../../DATASET.md)*
