# Anil-matcha/awesome-abliterated-llms

⭐ 10 · NOASSERTION · 推送 2026-11-24 · [GitHub](https://github.com/Anil-matcha/awesome-abliterated-llms) · [官网](https://muapi.ai/abliterated-llm-api) · 个人维护

**Muapi 上已部署去审查 LLM 端点的开发者使用指南**

面向开发者的托管端点使用指南：整理 Muapi 平台上约 20 个 abliterated/derestricted 模型路由（Qwen、Llama、GLM、Gemma、DeepSeek 蒸馏版等），给出 curl/Python/JavaScript 的提交与轮询示例、流式 SSE 用法、OpenAI 兼容端点的 agent 工具调用指引，以及按成本/上下文/输入类型/推理模式选端点的核对清单。README 明确声明不提供 benchmark 排名，端点名称不能证明上游权重与许可，需查实时页面验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 20 个已部署去审查模型端点的目录与选择核对项
- curl 提交-轮询、SSE 流式与 /models 能力查询示例
- OpenAI 兼容端点的 agent 工具调用与权限核查指引
- 声明无 benchmark 排名，要求分离拒绝行为与准确性评估

## 适用场景

- 通过统一 API 试用多个去审查模型变体
- 为应用接入文本生成或图像理解端点
- 为编码 agent 选择支持工具调用的模型路由

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > A practical guide to deployed abliterated and derestricted LLM endpoints on Muapi, with model comparisons and copy
> L5: This repository focuses on using the hosted endpoints through one API. It is a developer guide, while awesome-uncens

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/awesome-abliterated-llms 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-10-29", "2026-11-06", "2026-11-08", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 11
    line [3, 4, 5, 4, 5, 10, 10]
```

2026-10-18 3 → 2026-12-15 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d43b9c625e1b` · [字段定义](../../DATASET.md)*
