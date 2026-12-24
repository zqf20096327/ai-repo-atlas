# SStan1/ConTra-Context-That-Travels

⭐ 10 · Python · 推送 2026-12-13 · [GitHub](https://github.com/SStan1/ConTra-Context-That-Travels) · [官网](https://sstan1.github.io/ConTra-Context-That-Travels/) · 个人维护

**为 RAG 检索生成上下文前缀的 RL 训练框架**

ConTra 用强化学习训练 Qwen3.5 系列小模型（0.8B–4B），在索引阶段读取目标 chunk 及其上下文，生成紧凑且有来源支撑的上下文前缀并拼接到 chunk 前，增强后的文本同时用于嵌入检索与重排序，前缀可跨查询复用。项目同时发布 RecoBench 基准（五个应用语料加三种上下文扰动条件），并给出 ConTEB 与索引速度的评测结果。面向构建 RAG 检索管线的研究者与工程师，提供论文、Hugging Face 模型与方法说明页。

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

- RL 训练 0.8B–4B 模型生成上下文前缀，前缀在嵌入检索与重排序间复用
- 发布 RecoBench 基准：5 个应用语料 + 3 种上下文扰动条件
- README 给出 ConTEB、RecoBench 的 nDCG@10 评测表与单卡 H100 索引速度对比数据
- 模型权重通过 Hugging Face 链接发布

## 适用场景

- 为 RAG 索引管线批量生成 chunk 的上下文前缀
- 在长文档与扰动上下文条件下评测检索增强方法
- 训练小模型替代大模型前缀生成以降低索引成本

## 场景标签

`RAG` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  ConTra: A Training Framework for Effective Contextual Retrieval via Prefix Generation
> L24: ConTra uses reinforcement learning (RL) to train Qwen3.5 models to write compact, source-supported context prefixes

## 星数曲线

```mermaid
xychart-beta
    title "SStan1/ConTra-Context-That-Travels 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `75d2c8c70df7` · [字段定义](../../DATASET.md)*
