# purppii/nsfw-llm

⭐ 56 · 推送 2026-12-21 · [GitHub](https://github.com/purppii/nsfw-llm) · 组织维护

**为开发者提供去审查化语言模型的 API 平台**

Abitmodels 是一个托管 abliterated 语言模型的 API 平台：这类开源权重模型在权重层面移除了拒绝行为，而非依赖提示词规避。API 采用常见 LLM 提供商的 chat-completions 格式，兼容 OpenAI 请求/响应模式，支持 Bearer-token 密钥认证、流式响应与按密钥的用量计量。覆盖 LLaMA、Mistral、GPT 风格衍生的多个模型家族；模型可用性与定价见其网站。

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

- 提供多种 abliterated 模型家族（LLaMA/Mistral/GPT 风格衍生）
- OpenAI 兼容的请求/响应模式
- Bearer-token API key 认证与按密钥用量计量
- 支持流式响应

## 适用场景

- 通过统一的 chat-completions API 调用去审查化模型
- 需要流式输出的文本生成应用接入
- 用 API key 管理与计量多用户用量

## 场景标签

 · 领域:LLM 基础设施/API 平台

## 证据(README 行号)

> L8: Abitmodels is an API platform for abliterated language models — open-weight models that
> L10: The API follows the familiar chat-completions format used by most LLM providers.

## 星数曲线

```mermaid
xychart-beta
    title "purppii/nsfw-llm 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 59
    line [19, 30, 56]
```

2026-12-21 19 → 2026-12-24 56（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1fa4a566c267` · [字段定义](../../DATASET.md)*
