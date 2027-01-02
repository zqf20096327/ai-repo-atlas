# Free-The-Ai/free-ai

⭐ 38 · Astro · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Free-The-Ai/free-ai) · [官网](https://freetheai.org) · 个人维护

**为开发者提供单一 OpenAI 兼容 API 聚合多家模型并按 token 计费**

FreeTheAI 是一个 AI 模型市场：用户注册一个账号、持一把 API key，即可调用 GPT、Claude、Gemini、Grok、GLM、Kimi、MiniMax 等多家供应方的模型，从单一钱包按各供应方标价按 token 计费，无订阅制。接口兼容 OpenAI 协议，同时支持 Chat Completions、Responses 与 Anthropic Messages 格式，支持流式、工具调用与带来源的网络搜索。提供 Python/JS/Go 官方 SDK 与示例代码；曾有的免费额度已于 2026 年 11 月 10 日对多数账号关闭，旧域名与旧 key 已失效。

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

- 一把 API key 与一个钱包接入多家供应方模型，按 token 计费
- 兼容 OpenAI 协议，并支持 Chat Completions、Responses、Anthropic Messages 三种接口
- 支持流式输出、工具调用与带来源的网络搜索
- 提供 Python、JavaScript/TypeScript、Go 官方 SDK 及示例代码库

## 适用场景

- 用一个 key 在多个大模型供应方之间调用模型并统一计费
- 把现有的 OpenAI 兼容客户端（如 SillyTavern、Cline）指向新网关
- 为编码 agent 提供统一接入端点与 SKILL.md 配置指引

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: FreeTheAI is an AI model marketplace with one OpenAI-compatible API. One account and one API key reach models from 
> L55: Chat Completions, Responses, and Anthropic Messages are supported, with streaming and tool calls. Claude Code and t

## 星数曲线

```mermaid
xychart-beta
    title "Free-The-Ai/free-ai 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-15", "2027-01-02"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-12-03 39 → 2027-01-02 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0c0b731f994b` · [字段定义](../../DATASET.md)*
