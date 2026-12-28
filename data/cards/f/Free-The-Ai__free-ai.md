# Free-The-Ai/free-ai

⭐ 38 · Astro · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Free-The-Ai/free-ai) · [官网](https://freetheai.org) · 个人维护

**开发者用单个 OpenAI 兼容密钥访问多家模型并按 token 付费的 API 网关**

FreeTheAI 提供 OpenAI 兼容的 API 网关：一个账户一个密钥即可访问 GPT、Claude、Gemini、Grok、GLM、Kimi、MiniMax 等多家提供商的模型，按各提供商标价从统一钱包按 token 计费，无订阅。支持流式输出、工具调用、带来源引用的联网搜索；同时兼容 Chat Completions、Responses 与 Anthropic Messages 三种接口。免费层已于 2026 年 11 月 10 日对多数账户关闭，现为付费使用；需在 freetheai.org 注册充值后使用新域名 base URL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 base URL，一个密钥接入多家模型提供商
- 统一钱包按 token 计费，默认路由到所关注提供商中最低价者
- 支持 Chat Completions、Responses、Anthropic Messages 接口及流式与工具调用
- 提供 Python/JS/Go 官方 SDK、examples 示例与面向编码 agent 的 SKILL.md

## 适用场景

- 用一个 API 密钥在多个模型提供商之间按价格路由请求
- 把 SillyTavern、Open WebUI、Cline 等现有应用接到统一网关
- 让编码 agent 通过 SKILL.md 为用户的工具配置模型访问

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: FreeTheAI is an AI model marketplace with one OpenAI-compatible API. One account and one API key reach models from 
> L55: Chat Completions, Responses, and Anthropic Messages are supported, with streaming and tool calls. Claude Code and t
> L61: |Python|`pip install freetheai`|freetheai-python|

## 星数曲线

```mermaid
xychart-beta
    title "Free-The-Ai/free-ai 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-15", "2026-12-28"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-11-29 39 → 2026-12-28 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2c582ea3ac8b` · [字段定义](../../DATASET.md)*
