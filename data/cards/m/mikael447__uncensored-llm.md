# mikael447/uncensored-llm

⭐ 14 · 推送 2026-12-16 · [GitHub](https://github.com/mikael447/uncensored-llm) · 个人维护

**面向研究者的去审查模型 API 服务**

Abitmodels 提供一组经 abliteration 处理（修改权重移除拒答机制）的语言模型，通过 API 形式对外服务。接口为 OpenAI 兼容的 chat/completions 端点，使用 Bearer-token 认证，请求与响应均为 JSON。模型覆盖 Uncensored LLaMA 系、Abliterated Mistral 系及社区未过滤检查点。README 说明其定位为研究模型对齐、拒答机制与可解释性提供工具。README 未给出自部署安装方式或定价信息。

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

- 提供 OpenAI 兼容的 chat/completions API 端点
- 模型经权重修改移除拒答行为，不依赖越狱提示词
- 收录 LLaMA、Mistral 系及社区未过滤检查点
- Bearer-token 认证与 JSON 请求/响应

## 适用场景

- 研究模型对齐与拒答机制
- 通过 OpenAI 兼容接口调用未对齐模型
- 分析 abliteration 对模型行为的影响

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A collection of abliterated (refusal-removed) language models, served as an uncensored API.
> L18: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "mikael447/uncensored-llm 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 5 --> 16
    line [6, 15, 14, 14]
```

2026-12-18 6 → 2026-12-23 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6fb830d2b735` · [字段定义](../../DATASET.md)*
