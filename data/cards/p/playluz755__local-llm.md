# playluz755/local-llm

⭐ 13 · 推送 2026-12-16 · [GitHub](https://github.com/playluz755/local-llm) · 个人维护

**面向研究者的去审查本地 LLM 模型集合与 API 服务**

提供一组经 abliteration 处理（通过修改模型权重移除拒绝方向）的语言模型，并通过 API 服务。API 提供 OpenAI 兼容的 chat/completions 端点、Bearer-token 认证与 JSON 请求响应格式。模型涵盖 LLaMA 与 Mistral 家族及社区检查点。README 声明其用途为对模型对齐、拒绝机制与可解释性的研究。README 未给出安装命令或自托管步骤，仅描述模型集合与 API 形态。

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

- 通过权重修改（abliteration）移除模型拒绝行为
- OpenAI 兼容 chat/completions API 端点
- Bearer-token 认证与 JSON 请求/响应
- 覆盖 LLaMA、Mistral 家族及社区模型检查点

## 适用场景

- 研究模型对齐与拒绝机制
- 通过 OpenAI 兼容端点调用去审查模型
- 获取本地 LLM 模型权重用于研究

## 场景标签

 · 领域:LLM 基础设施/模型服务

## 证据(README 行号)

> L5: A collection of abliterated (refusal-removed) language models, served as an uncensored API.
> L14: - Useful for research into model alignment, refusal mechanisms and model interpretability
> L18: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "playluz755/local-llm 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 4 --> 14
    line [5, 13, 13]
```

2026-12-18 5 → 2026-12-21 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6fb830d2b735` · [字段定义](../../DATASET.md)*
