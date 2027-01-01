# dg/ai-access

⭐ 70 · PHP · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/dg/ai-access) · [官网](https://ai-access.deegee.dev) · 个人维护

**统一接口接入 OpenAI/Claude/Gemini 等 AI 模型的 PHP 库**

面向 PHP 开发者的多供应商 AI 接入库：为 OpenAI、Claude、Gemini、DeepSeek、Grok 提供一致的客户端接口，支持多轮对话、系统指令、流式输出、工具调用、推理力度设置、token 用量统计、批处理与 embeddings。切换供应商只需改一行客户端初始化代码；供应商特有选项以类型化命名参数显式暴露，另提供兼容 OpenAI 方言端点的通用客户端。零依赖，仅需 PHP 8.3+ 与 curl，通过 Composer 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个接口接入 OpenAI、Claude、Gemini、DeepSeek、Grok，切换供应商只改一行
- 支持流式输出、工具调用、推理力度、批处理、embeddings 与 token 用量/缓存统计
- 通用客户端兼容 OpenAI 方言端点（Ollama、Mistral、OpenRouter、Together、vLLM、Azure）
- 零依赖，纯 PHP + curl，供应商选项以类型化命名参数暴露

## 适用场景

- 在 PHP 项目中接入多家 AI 模型并保留随时切换供应商的能力
- 实现多轮对话聊天机器人
- 需要流式输出或工具调用的 PHP 应用
- 通过通用客户端连接 Ollama/vLLM 等本地或第三方 OpenAI 方言端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: AI Access for PHP
> L8: **One clean PHP interface for OpenAI, Claude, Gemini, DeepSeek and Grok.** Write your AI integration once, switch pr
> L55: The last column is the generic client for anything speaking the OpenAI dialect:

## 星数曲线

```mermaid
xychart-beta
    title "dg/ai-access 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-01"]
    y-axis "stars" 68 --> 71
    line [69, 70, 70]
```

2026-12-03 69 → 2027-01-01 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e0bdfc8c4aca` · [字段定义](../../DATASET.md)*
