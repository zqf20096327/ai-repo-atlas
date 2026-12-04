# mozilla-ai/any-llm

⭐ 2,274 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/mozilla-ai/any-llm) · [官网](https://docs.mozilla.ai/any-llm) · 组织维护

**统一接口调用多家 LLM 提供商的 Python SDK**

面向开发者的 Python SDK，通过单一 completion 接口调用 OpenAI、Anthropic、Azure、Mistral、Ollama 等 LLM 提供商，切换提供商只需改字符串，无需改代码。底层复用各提供商官方 SDK，无需代理服务器，支持流式输出、工具调用与 Responses API；提供 Direct API 函数与 AnyLLM 类两种用法，后者支持连接池复用。要求 Python 3.11+，按需以 extras 安装各提供商依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 completion 接口覆盖多家提供商，切换仅需改字符串
- 复用官方提供商 SDK，无需代理服务器
- 支持流式输出、工具调用、Responses API 与 list_models
- 提供 LiteLLM 迁移路径，环境变量可直接沿用

## 适用场景

- 在同一应用中切换或组合多家 LLM 提供商
- 将现有 LiteLLM 项目迁移到统一接口
- 通过 OpenAI 兼容端点接入未列出的网关或本地服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Communicate with any LLM provider using a single, unified interface.**
> L93: - **Simple, unified interface** - Single function for all providers, switch models with just a string change
> L164: The landscape of LLM provider interfaces is fragmented. While OpenAI's API has become the de facto standard, provi

## 星数曲线

```mermaid
xychart-beta
    title "mozilla-ai/any-llm 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2224 --> 2278
    line [2239, 2241, 2228, 2249, 2250, 2251, 2252, 2253, 2257, 2259, 2260, 2263, 2265, 2267, 2268, 2269, 2271, 2274]
```

2026-11-01 2,239 → 2026-12-04 2,274（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `551064904c90` · [字段定义](../../DATASET.md)*
