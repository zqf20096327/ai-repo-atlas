# hotchpotch/openai-api-server-via-codex

⭐ 98 · Go · Apache-2.0 · 推送 2026-11-04 · [GitHub](https://github.com/hotchpotch/openai-api-server-via-codex) · [官网]( ) · 个人维护

**把 ChatGPT 订阅内的 Codex 额度暴露为 OpenAI 兼容 API 的本地代理服务器**

非官方 Go 服务器：读取 ~/.codex/auth.json 中的 ChatGPT 登录凭据，将 Codex 后端封装为 OpenAI 兼容的 Responses 与 Chat Completions API，支持流式、tools、结构化输出、图像与音频转录；OpenAI SDK 只需改 base URL 即可复用。默认绑定 127.0.0.1，日志脱敏，可用 --api-key 保护入站请求；用量受订阅额度限制，超出可能产生额外费用。提供 uvx、独立二进制、Docker、go install 多种分发方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI SDK 仅需改 base URL 与占位 API key 即可接入
- Responses/Chat Completions、流式、tools、结构化输出、图像与音频转录
- 双层认证：Codex auth.json 上游凭据 + 可选 --api-key 入站保护
- uvx/wheel、独立二进制、GHCR Docker、go install 多种安装路径

## 适用场景

- 让本地脚本和工具复用 ChatGPT 订阅额度，而不按 token 支付 Platform API 费用
- 复用为 openai-python/LangChain/LiteLLM 编写的现有代码
- 给无法直连 Codex 后端的工具提供统一本地 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: much like the OpenAI API. This unofficial server exposes it as an
> L12: OpenAI-compatible API, so OpenAI SDKs and existing tools can use your ChatGPT
> L102: |OpenAI compatibility|Responses, Chat Completions, streaming, tools, structured output, images, and audio transcri

## 星数曲线

```mermaid
xychart-beta
    title "hotchpotch/openai-api-server-via-codex 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-21", "2026-11-29"]
    y-axis "stars" 83 --> 99
    line [85, 86, 87, 88, 89, 84, 93, 94, 96, 97, 98, 98]
```

2026-10-27 85 → 2026-11-29 98（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ef126dcc248d` · [字段定义](../../DATASET.md)*
