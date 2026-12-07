# R6410418/Jackrong-llm-finetuning-guide

⭐ 1,768 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/R6410418/Jackrong-llm-finetuning-guide) · [官网](https://r6410418.github.io/Jackrong-llm-finetuning-guide/) · 个人维护 · 中文 README

**开源语言模型微调与蒸馏教程知识库（Colab/Kaggle 配方）**

面向首次做微调的学习者的教程型知识库：按笔记本/脚本逐段讲解数据准备、CoT 蒸馏、SFT、奖励式 RL（GRPO/GSPO 风格）与导出部署，环境覆盖 Google Colab、Kaggle 与本地 Python，技术栈基于 Unsloth、LoRA/PEFT、PyTorch、Hugging Face。附模型发布表、数据集目录与下载工具、MTP GGUF 转换工具链，提供英/中/韩/日多语言文档，Apache-2.0 许可。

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

- 7 条训练配方覆盖 CoT 蒸馏 SFT、LoRA SFT、GSPO 风格 RL、冷启动 SFT+GRPO
- 训练环境覆盖 Colab、Kaggle 与本地 Python 脚本
- 数据集目录含推理/代码/对话数据及下载工具
- 提供英/中/韩/日四语文档与引用条目

## 适用场景

- 第一次做 LoRA/QLoRA 微调时照配方跑通全流程
- 将教师模型推理能力蒸馏到小型开源模型
- 查找推理、代码、对话类训练数据集并下载
- 将微调后模型导出为 GGUF 部署

## 场景标签

`教程课程` `微调` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L3: A practical guide to distillation, supervised and reward-based training, and local deployment for open language mode
> L20: Each guide follows the published notebook or script through setup, data, training, and export.
> L67:   title = {Jackrong LLM Fine-Tuning Guide: An Educational LLM Fine-Tuning Knowledge Base},

## 星数曲线

```mermaid
xychart-beta
    title "R6410418/Jackrong-llm-finetuning-guide 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1713 --> 1773
    line [1718, 1730, 1733, 1739, 1743, 1745, 1747, 1748, 1751, 1757, 1758, 1759, 1760, 1761, 1762, 1760, 1763, 1766, 1767, 1768]
```

2026-11-07 1,718 → 2026-12-07 1,768（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `83856b444a5b` · [字段定义](../../DATASET.md)*
