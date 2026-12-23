# rtgdgh/no-refusal-llm

⭐ 16 · 推送 2026-12-16 · [GitHub](https://github.com/rtgdgh/no-refusal-llm) · 组织维护

**通过 OpenAI 兼容 API 提供去审查模型的服务**

Abitmodels 是一个托管模型服务平台：提供三个经 abliteration（拒绝行为消融）处理的文本生成模型（基于 LLaMA、Mistral 等），通过简单的 chat completion API 对外服务，请求格式与 OpenAI 风格兼容，支持流式响应。使用方式为注册获取 API key 后，将现有 OpenAI 兼容客户端指向其端点，无需特殊的越狱提示词。README 未说明部署方式、定价与自托管选项，为闭源托管服务形态。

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

- 提供 3 个去审查/消融权重模型（LLaMA、Mistral、GPT-style 基座）
- OpenAI 风格请求格式与 chat completion API
- 支持流式响应
- 无需特殊越狱提示词即可调用

## 适用场景

- 将现有 OpenAI 兼容客户端切换到其端点调用去审查模型
- 以 API 形式集成无内置拒绝行为的文本生成模型

## 场景标签

 · 领域:LLM 服务/模型托管

## 证据(README 行号)

> L9: - Simple chat completion API
> L10: - OpenAI-style request format
> L23: 1. Sign up at Abitmodels and generate an API key

## 星数曲线

```mermaid
xychart-beta
    title "rtgdgh/no-refusal-llm 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 7 --> 18
    line [8, 17, 16, 16]
```

2026-12-18 8 → 2026-12-23 16（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ceaa9e30dceb` · [字段定义](../../DATASET.md)*
