# mikael447/uncensored-chatbot

⭐ 56 · 推送 2026-12-21 · [GitHub](https://github.com/mikael447/uncensored-chatbot) · 组织维护

**面向需要无审查输出的用户托管 abliterated 模型的 API**

Abitmodels 提供去除拒绝行为的 abliterated 语言模型的托管推理服务：通过对模型权重中的"拒绝方向"做消融，使模型在不使用 prompt 注入或越狱话术的情况下不再拒绝请求。服务端点采用 OpenAI 兼容的请求与响应格式，使用 API key 认证，提供多个 abliterated 模型系列。README 附有免责声明，注明用户需自行遵守适用法律及所集成的第三方服务条款。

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

- 托管 API 形式提供 abliterated（权重级去拒绝）模型推理
- OpenAI 兼容的请求与响应格式
- API key 认证接入
- 提供多个 abliterated 模型系列

## 适用场景

- 通过 OpenAI 兼容 API 调用去审查的模型推理
- 为集成的应用配置无拒绝行为的模型后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: - Uncensored inference through a hosted API
> L20: - OpenAI-compatible request and response format

## 星数曲线

```mermaid
xychart-beta
    title "mikael447/uncensored-chatbot 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 14 --> 59
    line [17, 29, 56]
```

2026-12-21 17 → 2026-12-24 56（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a571955a3157` · [字段定义](../../DATASET.md)*
