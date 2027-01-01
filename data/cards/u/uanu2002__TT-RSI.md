# uanu2002/TT-RSI

⭐ 57 · Python · 推送 2026-11-30 · [GitHub](https://github.com/uanu2002/TT-RSI) · [官网](https://uanu2002.github.io/TT-RSI/) · 组织维护 · 中文 README

**TT-RSI 论文官方代码库：测试时递归自我改进提升 LLM 推理**

论文《Beyond Self-Consistency: Recursive Self-Improvement at Test Time》的官方仓库，提供 TL;DR、实验结果表、In-Context RSI 与 In-Weight RSI 两阶段的示例代码与训练命令，以及 BibTeX 引用条目。面向研究人员复现方法：先让模型带先前完整解答上下文重新解题，再通过 train.py 以无标签自蒸馏方式更新权重。实验在 Qwen3 系列模型上于 AIME/HMMT 等数学基准报告平均准确率。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- In-Context RSI：以先前完整解答为上下文重解问题
- In-Weight RSI：无标签自蒸馏更新模型权重
- 提供基于 torchrun 的多卡训练命令示例
- 在 AIME25/26、HMMT25/26、BRUMO25 基准报告结果表

## 适用场景

- 复现论文中测试时自我改进的推理流程
- 在 Qwen3 模型上运行无标签自蒸馏训练
- 对比 self-consistency 投票与 TT-RSI 的基线结果

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L25: arXiv
> L32: Test-time methods today mostly **vote**: sample independent answers, trust the majority. **TT-RSI** lets the model 
> L56: torchrun --standalone --nproc_per_node=4 train.py --model Qwen/Qwen3-4B --dataset data/aime26.json --output checkpo

## 星数曲线

```mermaid
xychart-beta
    title "uanu2002/TT-RSI 星数(近 17 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 61
    line [14, 27, 38, 39, 41, 42, 43, 45, 46, 47, 48, 52, 54, 53, 56, 57, 57]
```

2026-12-07 14 → 2027-01-01 57（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `88500491dc74` · [字段定义](../../DATASET.md)*
