# rasbt/reasoning-from-scratch

⭐ 6,313 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/rasbt/reasoning-from-scratch) · [官网](https://mng.bz/lZ5B) · 个人维护

**书籍配套代码：用 PyTorch 从零逐步实现推理 LLM**

《Build a Reasoning Model (From Scratch)》一书的官方代码仓库，从预训练基座模型（Qwen3）出发逐步添加推理能力，覆盖推理时扩展、GRPO 强化学习与蒸馏等方法。按 8 章组织，提供练习解答笔记本、MATH-500 验证脚本、GRPO 与蒸馏训练脚本及可下载的 checkpoint，另附 YouTube 视频课程。代码面向消费级硬件设计，第 2-4 章可在 CPU 运行，第 5-6 章建议使用 GPU；不接受扩展主章代码的贡献以保持与纸质书一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从预训练 Qwen3 基座出发逐步实现推理能力（推理时扩展、GRPO、蒸馏）
- 每章附练习解答笔记本与可选进阶材料（MMLU、LLM-as-a-judge 等）
- 提供第 6-8 章训练 checkpoint 的下载与 transformers 使用说明
- 主要章节面向消费级硬件，可自动利用可用 GPU

## 适用场景

- 跟书学习推理模型（CoT、GRPO、蒸馏）的代码实现细节
- 在消费级硬件上复现小型推理模型的训练过程
- 参考 GRPO 与蒸馏脚本做教学或实验

## 场景标签

`教程课程` `强化学习` `微调` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains the code for developing an LLM reasoning model and is the official code repository for the 
> L9: Reasoning is one of the most exciting and important recent advances in improving LLMs, but it’s also one of the easi
> L11: The methods described in this book walk you through the process of developing your own small-but-functional reasoni

## 星数曲线

```mermaid
xychart-beta
    title "rasbt/reasoning-from-scratch 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6133 --> 6329
    line [6149, 6169, 6179, 6189, 6192, 6196, 6203, 6213, 6216, 6220, 6224, 6228, 6231, 6233, 6242, 6245, 6249, 6253, 6257, 6263, 6269, 6279, 6282, 6288, 6297, 6310, 6313]
```

2026-12-02 6,149 → 2026-12-31 6,313（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9c37575257d1` · [字段定义](../../DATASET.md)*
