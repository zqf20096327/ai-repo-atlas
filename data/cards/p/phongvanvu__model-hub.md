# phongvanvu/model-hub

⭐ 10 · 推送 2026-12-16 · [GitHub](https://github.com/phongvanvu/model-hub) · 个人维护

**为用户提供去审查化模型的 API 推理平台**

Abitmodels 的仓库，记录一个以 abliterated（权重层面移除拒答机制）语言模型为内容的托管平台。平台通过 OpenAI 兼容的 chat/completions 端点提供托管推理，支持流式与非流式输出、API key 管理与按 key 的速率限制，托管 LLaMA、Mistral 等多个去审查模型家族及 GGUF 量化版本。使用方式为在平台注册生成 API key，定价与模型可用性在平台上查看。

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

- OpenAI 兼容的 chat/completions 托管推理端点
- 权重层面移除拒答机制的 abliterated 模型家族
- API key 管理与按 key 速率限制
- GGUF 量化版本支持低资源推理

## 适用场景

- 通过 API 调用无拒答行为的文本生成模型
- 为应用接入 OpenAI 兼容的推理端点
- 在低资源环境下运行量化版模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: This repo tracks the project behind Abitmodels, a platform serving abliterated language
> L16: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "phongvanvu/model-hub 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 4 --> 14
    line [5, 13, 12, 10, 10]
```

2026-12-18 5 → 2026-12-24 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `97506f1b75f5` · [字段定义](../../DATASET.md)*
