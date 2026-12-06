# Free-The-Ai/free-ai

⭐ 39 · Astro · MIT · 推送 2026-11-12 · [GitHub](https://github.com/Free-The-Ai/free-ai) · [官网](https://freetheai.org) · 个人维护

**一个 API key 接入多供应商模型的 API 网关市场**

FreeTheAI 提供 OpenAI 兼容的统一 API 端点，单个账户与密钥可访问 GPT、Claude、Gemini、Grok、GLM、Kimi、MiniMax 等多家供应商的模型，按 token 从单一钱包计费。支持 Chat Completions、Responses、Anthropic Messages 接口及流式、工具调用、联网搜索。提供 Python/JS/Go 官方 SDK 与示例代码，兼容 SillyTavern、Open WebUI 等应用。免费层已于 2026 年 11 月 10 日对多数账户关闭，现按用量付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 API key 与钱包访问多家供应商模型，按各供应商标价计费
- 支持 Chat Completions、Responses、Anthropic Messages 接口，含流式与工具调用
- 提供 Python、JavaScript/TypeScript、Go 官方 SDK 及 cookbook 示例
- 兼容任意 OpenAI API 应用（SillyTavern、Open WebUI、Cline 等）

## 适用场景

- 用一个 key 在多个 LLM 供应商间按需调用并统一计费
- 为 SillyTavern、Open WebUI 等应用配置多模型接入
- 在代码中通过官方 SDK 调用多供应商模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: FreeTheAI is an AI model marketplace with one OpenAI-compatible API. One account and one API key reach models from 
> L53: Chat Completions, Responses, and Anthropic Messages are supported, with streaming and tool calls. Claude Code and t

## 星数曲线

```mermaid
xychart-beta
    title "Free-The-Ai/free-ai 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-25", "2026-12-06"]
    y-axis "stars" 35 --> 41
    line [36, 39, 40, 39, 39]
```

2026-11-06 36 → 2026-12-06 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a5df8e425d2f` · [字段定义](../../DATASET.md)*
