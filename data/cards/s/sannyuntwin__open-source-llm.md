# sannyuntwin/open-source-llm

⭐ 18 · 推送 2026-12-16 · [GitHub](https://github.com/sannyuntwin/open-source-llm) · 个人维护

**去审查语言模型集合，经 OpenAI 兼容 API 提供**

该仓库维护一组经 abliteration 处理（通过修改模型权重移除拒绝行为方向，而非叠加越狱提示）的语言模型，并以 API 形式对外提供文本生成。接口为 OpenAI 兼容的 chat/completions 端点，采用 Bearer-token 鉴权与 JSON 请求/响应格式。README 说明其适用对象为研究模型对齐、拒绝机制与可解释性的使用者，收录 LLaMA、Mistral 系列及社区检查点。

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

- abliteration 方式修改权重移除拒绝行为，非依赖提示词越狱
- OpenAI 兼容 chat/completions 端点，Bearer-token 鉴权
- 收录 LLaMA、Mistral 系列 unfiltered 模型与社区检查点

## 适用场景

- 通过 OpenAI 兼容 API 调用去审查语言模型
- 研究模型对齐、拒绝机制与可解释性

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: A collection of abliterated (refusal-removed) language models, served as an uncensored API.
> L18: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "sannyuntwin/open-source-llm 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 7 --> 19
    line [8, 18, 18]
```

2026-12-18 8 → 2026-12-21 18（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6fb830d2b735` · [字段定义](../../DATASET.md)*
