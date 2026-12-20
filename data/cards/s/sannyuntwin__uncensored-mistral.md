# sannyuntwin/uncensored-mistral

⭐ 16 · 推送 2026-12-16 · [GitHub](https://github.com/sannyuntwin/uncensored-mistral) · 个人维护

**面向研究者的去审查（abliterated）模型 API 服务**

Abitmodels 提供一组经 abliteration 处理（通过修改模型权重移除拒绝行为）的语言模型，并以 API 形式对外提供。API 为 OpenAI 兼容的 chat/completions 端点，使用 Bearer-token 认证，请求与响应均为 JSON 格式。收录模型包括去审查的 LLaMA 系、abliterated Mistral 系及社区未过滤检查点。README 声明其用途为模型对齐、拒绝机制与可解释性研究；未给出安装步骤或本地部署说明。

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

- OpenAI 兼容的 chat/completions API 端点
- 通过权重修改（abliteration）移除模型拒绝行为，而非叠加越狱提示
- 提供 LLaMA/Mistral 系去审查模型及社区检查点
- Bearer-token 认证与 JSON 请求/响应

## 适用场景

- 研究模型对齐与拒绝机制
- 通过兼容 API 调用去审查模型生成文本

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: A collection of abliterated (refusal-removed) language models, served as an uncensored API.
> L18: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "sannyuntwin/uncensored-mistral 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 6 --> 17
    line [7, 16, 16]
```

2026-12-18 7 → 2026-12-20 16（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6fb830d2b735` · [字段定义](../../DATASET.md)*
