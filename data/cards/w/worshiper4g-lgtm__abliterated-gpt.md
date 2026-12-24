# worshiper4g-lgtm/abliterated-gpt

⭐ 56 · 推送 2026-12-21 · [GitHub](https://github.com/worshiper4g-lgtm/abliterated-gpt) · 个人维护

**面向需要无审查模型调用者的 abliterated 模型 API 平台**

Abitmodels 是一个托管 abliterated 语言模型的 API 平台：这类开源权重模型在权重层面移除了拒答行为，而非依赖提示词技巧。API 采用多数 LLM 提供商通用的 chat-completions 格式，兼容 OpenAI 请求/响应 schema，支持 Bearer-token API key 认证、流式响应与按 key 的用量计量。提供 LLaMA、Mistral、GPT 风格衍生的多个模型家族，模型可用性与定价在官网列出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 LLaMA/Mistral/GPT 风格的多个 abliterated 模型家族
- OpenAI 兼容的请求/响应 schema
- 支持流式响应与按 key 用量计量
- Bearer-token API key 认证

## 适用场景

- 通过 chat-completions 格式调用 abliterated 模型生成文本
- 为需要流式输出的应用接入这些模型 API
- 按 API key 统计用量

## 场景标签

 · 领域:LLM 模型服务/API 平台

## 证据(README 行号)

> L8: Abitmodels is an API platform for abliterated language models — open-weight models that
> L10: The API follows the familiar chat-completions format used by most LLM providers.

## 星数曲线

```mermaid
xychart-beta
    title "worshiper4g-lgtm/abliterated-gpt 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15 --> 59
    line [18, 28, 56]
```

2026-12-21 18 → 2026-12-24 56（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1fa4a566c267` · [字段定义](../../DATASET.md)*
