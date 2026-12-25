# lizhuofan-curry/LLM-Pretrain-And-Infra

⭐ 5 · Python · 推送 2026-12-24 · [GitHub](https://github.com/lizhuofan-curry/LLM-Pretrain-And-Infra) · 个人维护 · 中文 README

**大模型架构与预训练学习仓库：手写 GQA/MLA/MoE 与训练管线**

个人的大模型预训练学习与实践仓库，作为 Datawhale hugging-infra 课程打卡与《大模型预训练》1~8 章实战的载体：覆盖现代 Decoder-only 架构（GQA/MLA/RoPE/MoE/SSM）、手写 BPE、datatrove 数据清洗去重、WSD 训练稳定性，以及基于《全唐诗》从零训练 5M~80M 写诗模型的大作业。代码通过 uv 管理 src/minillm 可安装包，各模块单向依赖该底座，配合打卡时间表与目录结构文档组织。面向跟随同一课程路线的学习者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 GQA/MLA/RoPE/MoE/SSM 等现代架构的手写实践
- datatrove 清洗 + MinHash/LSH 去重的数据工程管线
- uv 管理统一代码底座，模块单向依赖 src/minillm
- 基于《全唐诗》从零训练 5M/28M/80M 写诗模型

## 适用场景

- 跟随 hugging-infra 课程完成大模型架构打卡
- 实践预训练数据清洗、去重与分词器训练
- 从零训练迷你写诗大模型作为大作业

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L14: 本仓库是 Transformer 入门实践与底层原理（经典架构手写 + `7/7` 论文精读）的直接延续，聚焦 **现代 Decoder-only 大模型演进** 与 **预训练系统底层**：
> L16: - **主线打卡**：Datawhale hugging-infra · 大模型架构与训练（`2026-12-13` 开营，`Task 0 ~ Task 6`）；
> L17: - **系统实战**：《大模型预训练》1~8 章工业级全链路（环境工程 / 手写 BPE / `datatrove` 清洗去重 / 现代 `MiniLLM` 含 MoE / WSD 稳定性 / `poetry-llm` 从零写诗大

## 星数曲线

```mermaid
xychart-beta
    title "lizhuofan-curry/LLM-Pretrain-And-Infra 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-19 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `61462d2ba909` · [字段定义](../../DATASET.md)*
