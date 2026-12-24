# rtgdgh/abliterated-gpt

⭐ 52 · 推送 2026-12-21 · [GitHub](https://github.com/rtgdgh/abliterated-gpt) · 个人维护

**面向需要无审查模型用户的 LLM API 平台**

Abitmodels 是一个托管 abliterated（权重层面移除拒绝行为）开源语言模型的 API 平台，支持 LLaMA、Mistral、GPT 系衍生模型。API 采用与多数 LLM 提供商相同的 chat-completions 格式与 OpenAI 兼容的请求/响应 schema，支持 Bearer-token 密钥认证、流式响应和按密钥的用量计量。模型可用性与定价列于其官网，README 未提供本地部署方式。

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

- 提供权重层面移除拒绝行为的 abliterated 模型
- OpenAI 兼容的 chat-completions 请求/响应格式
- 支持流式响应与 Bearer-token 密钥认证
- 按密钥进行用量计量

## 适用场景

- 通过 chat-completions 格式调用无审查语言模型
- 按 API key 管理与计量模型使用量
- 以流式方式获取模型响应

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Abitmodels is an API platform for abliterated language models — open-weight models that
> L10: The API follows the familiar chat-completions format used by most LLM providers.

## 星数曲线

```mermaid
xychart-beta
    title "rtgdgh/abliterated-gpt 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 55
    line [16, 28, 52]
```

2026-12-21 16 → 2026-12-24 52（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1fa4a566c267` · [字段定义](../../DATASET.md)*
