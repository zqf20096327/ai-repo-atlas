# tagilla0000/no-refusal-llm

⭐ 58 · 推送 2026-12-21 · [GitHub](https://github.com/tagilla0000/no-refusal-llm) · 个人维护

**去审查语言模型的 API 托管平台，OpenAI 兼容格式调用**

Abitmodels 是一个托管去审查（abliterated）语言模型的 API 平台，模型在权重层面移除拒答行为。API 采用多数 LLM 提供商通用的 chat-completions 格式，请求/响应遵循 OpenAI 兼容 schema，支持 Bearer-token API key 认证、流式响应与按 key 的用量计量。提供 LLaMA、Mistral、GPT 风格衍生的多个模型家族；模型可用性与定价需到网站查看，README 未给出自托管安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供多个 abliterated 模型家族（LLaMA/Mistral/GPT 风格衍生）
- OpenAI 兼容的 chat-completions 请求/响应 schema
- Bearer-token API key 认证与按 key 用量计量
- 支持流式响应

## 适用场景

- 通过 OpenAI 兼容 API 接入去审查语言模型
- 需要流式输出与用量计量的应用后端集成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Abitmodels is an API platform for abliterated language models — open-weight models that
> L10: The API follows the familiar chat-completions format used by most LLM providers.
> L15: - OpenAI-compatible request/response schema

## 星数曲线

```mermaid
xychart-beta
    title "tagilla0000/no-refusal-llm 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 61
    line [19, 33, 58]
```

2026-12-21 19 → 2026-12-24 58（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1fa4a566c267` · [字段定义](../../DATASET.md)*
