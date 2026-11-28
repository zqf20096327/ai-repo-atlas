# softwaremill/sttp-ai

⭐ 106 · Scala · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/softwaremill/sttp-ai) · [官网](https://sttp-ai.softwaremill.com) · 组织维护

**Scala 开发者的多厂商 LLM API 客户端工具包**

SoftwareMill 维护的 sttp 项目家族成员，为 OpenAI、Claude（Anthropic）、Gemini（Google）、Jev（TypeSafe AI）及 OpenAI 兼容 API（Ollama、Grok、OpenRouter）提供非官方 Scala 客户端封装。基于 sttp client 描述请求与响应，按厂商分模块提供 sbt 依赖（openai/claude/gemini/jev），支持流式输出、结构化输出、工具调用与 agent 循环，并提供 agent-testkit 模块在不调用付费 API 的情况下测试 agent。支持 Scala 2.12/2.13/3（Jev 仅 Scala 3）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按厂商分模块的 Scala 客户端：openai、claude、gemini、jev
- 支持 OpenAI 兼容 API（Ollama、Grok、OpenRouter）
- 提供流式输出、结构化输出、工具调用与 agent 循环
- agent-testkit 模块支持不调用付费 API 测试 agent

## 适用场景

- 在 Scala 应用中接入 OpenAI/Claude/Gemini API
- 通过 OpenAI 兼容接口使用 Ollama 等本地运行时
- 为基于 LLM 的 agent 编写无需付费 API 的测试

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: * sttp ai: this project. Non-official Scala client wrapper for OpenAI, Claude (Anthropic), Gemini (Google), Jev (Ty
> L18: sttp-ai uses sttp client to describe requests and responses used in OpenAI, Claude (Anthropic), Gemini (Google), Je

## 星数曲线

```mermaid
xychart-beta
    title "softwaremill/sttp-ai 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-28"]
    y-axis "stars" 104 --> 107
    line [105, 106, 105, 106, 106]
```

2026-10-26 105 → 2026-11-28 106（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a3dcd92ed8bf` · [字段定义](../../DATASET.md)*
