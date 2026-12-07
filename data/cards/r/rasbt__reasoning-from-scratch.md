# rasbt/reasoning-from-scratch

⭐ 6,196 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/rasbt/reasoning-from-scratch) · [官网](https://mng.bz/lZ5B) · 个人维护

**书籍配套代码：从零用 PyTorch 实现推理 LLM**

《Build A Reasoning Model (From Scratch)》一书的官方代码仓库：以预训练基座模型（Qwen3）为起点，按章节逐步用 PyTorch 实现推理时扩展、基于可验证奖励的强化学习（GRPO）与蒸馏等推理方法，含各章练习解答的 Jupyter notebook、MATH-500 评测脚本、训练检查点下载脚本与聊天界面附录。面向希望动手理解推理模型原理的学习者，主线代码面向消费级硬件设计，第 5-6 章建议使用 GPU 复现结果；因对应纸质书，不接受扩展主章节代码的贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 章主线代码覆盖文本生成、验证器构建、推理时扩展、GRPO 与蒸馏
- 各章练习解答以 notebook 形式收录在对应章节目录
- 第 8 章提供教师输出生成（经 Ollama 或 OpenRouter）与蒸馏训练脚本
- 主线代码面向消费级硬件，GPU 可用时自动使用

## 适用场景

- 跟随书籍章节逐步实现并理解推理模型的训练方法
- 在消费级硬件上复现小规模 GRPO 与蒸馏实验
- 学习 MATH-500、MMLU 等 LLM 评测方法

## 场景标签

`模型评测` `强化学习` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for developing an LLM reasoning model and is the official code repository for the 
> L9: Reasoning is one of the most exciting and important recent advances in improving LLMs, but it’s also one of the easi
> L33: In this book, we work with a pre-trained open-source base LLM (Qwen3) on top of which we code apply reasoning metho

## 星数曲线

```mermaid
xychart-beta
    title "rasbt/reasoning-from-scratch 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 5379 --> 6270
    line [5453, 5804, 5815, 5819, 5822, 5825, 5831, 5841, 5847, 5854, 5863, 5871, 5877, 5885, 5889, 5895, 5908, 5916, 5920, 5923, 6039, 6149, 6169, 6179, 6189, 6192, 6196]
```

2026-11-07 5,453 → 2026-12-07 6,196（+743）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `81c67c707ffa` · [字段定义](../../DATASET.md)*
