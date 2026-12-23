# sairaj027/uncensored-chatbot

⭐ 13 · 推送 2026-12-16 · [GitHub](https://github.com/sairaj027/uncensored-chatbot) · 个人维护

**经 abliteration 去审查的 LLM 集合，通过 API 提供文本生成**

Abitmodels 是一组经 abliteration 处理的语言模型集合：通过直接修改模型权重移除负责拒绝回答的内部方向，而非依赖叠加在原模型上的越狱提示词。以 API 形式提供，暴露 OpenAI 兼容的 chat/completions 端点，使用 Bearer token 认证，请求与响应均为 JSON。模型覆盖去审查的 LLaMA 系、Mistral 系及社区无过滤检查点，README 说明其面向模型对齐、拒绝机制与可解释性研究。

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

- 通过权重修改实现去审查，行为在更新后保持稳定
- OpenAI 兼容 chat/completions 端点
- Bearer-token 认证与 JSON 请求/响应
- 模型含 LLaMA 系、Mistral 系与社区检查点

## 适用场景

- 研究模型对齐与拒绝机制
- 研究模型可解释性
- 通过 API 调用去审查模型进行文本生成

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: A collection of abliterated (refusal-removed) language models, served as an uncensored API.
> L18: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "sairaj027/uncensored-chatbot 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6 --> 16
    line [7, 15, 13, 13]
```

2026-12-18 7 → 2026-12-23 13（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6fb830d2b735` · [字段定义](../../DATASET.md)*
