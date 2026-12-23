# santiagodaglio/uncensored-api

⭐ 14 · 推送 2026-12-16 · [GitHub](https://github.com/santiagodaglio/uncensored-api) · 个人维护

**面向研究者的无审查模型 API 服务**

提供一组经过 abliteration 处理（移除拒绝行为）的语言模型，并通过 API 对外提供服务。abliteration 通过直接修改模型权重删除负责拒绝行为的内部方向，而非依赖叠加在原模型上的越狱提示词，因此行为在版本更新间保持稳定。API 提供与 OpenAI 兼容的 chat/completions 端点、Bearer-token 认证与 JSON 请求/响应格式。模型覆盖无审查 LLaMA 家族、abliterated Mistral 家族及社区无过滤检查点，README 提及可用于模型对齐、拒绝机制与可解释性研究。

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

- 提供 OpenAI 兼容的 chat/completions 端点与 Bearer-token 认证
- 通过修改权重移除拒绝行为的 abliterated 模型集合
- 收录 LLaMA、Mistral 家族及社区无过滤检查点

## 适用场景

- 研究模型对齐与拒绝机制
- 调用无审查模型进行可解释性实验
- 通过 OpenAI 兼容接口访问 abliterated 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A collection of abliterated (refusal-removed) language models, served as an uncensored API.
> L18: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "santiagodaglio/uncensored-api 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6 --> 16
    line [7, 15, 14, 14]
```

2026-12-18 7 → 2026-12-23 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6fb830d2b735` · [字段定义](../../DATASET.md)*
