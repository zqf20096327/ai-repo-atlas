# santiagodaglio/llm-api

⭐ 11 · 推送 2026-12-16 · [GitHub](https://github.com/santiagodaglio/llm-api) · 个人维护

**托管无审查消融模型的 OpenAI 兼容 API 服务**

Abitmodels 是一个托管 API 服务，提供移除拒绝行为（abliterated）的开源权重语言模型，通过 OpenAI 兼容的 chat completions 端点对外服务，无需越狱提示词即可直接得到模型响应。支持 API key 认证与流式/非流式响应，README 列出多个消融模型家族，并给出上线地址与 Roadmap，未提供本地部署说明。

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

- OpenAI 兼容 chat completions 端点
- API key 认证与流式/非流式响应
- 提供多个消融模型家族
- 模型默认直接响应，无需越狱提示

## 适用场景

- 通过 OpenAI 兼容接口调用消融模型
- 需要流式输出的聊天应用接入

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Abitmodels serves abliterated language models — open-weight models with refusal behavior
> L18: - OpenAI-compatible chat completions endpoint

## 星数曲线

```mermaid
xychart-beta
    title "santiagodaglio/llm-api 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5 --> 15
    line [6, 14, 13, 11, 11]
```

2026-12-18 6 → 2026-12-23 11（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2839c431adfe` · [字段定义](../../DATASET.md)*
