# astmirzhan/Catastrophic-Forgetting-Fft-vs-Lora

⭐ 4 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/astmirzhan/Catastrophic-Forgetting-Fft-vs-Lora) · 个人维护

**小模型顺序微调中遗忘程度的研究代码与结果库**

一项课程研究项目，比较全量微调（FFT）与 LoRA 在小规模开源 LLM（Qwen2.5 0.5B/1.5B）顺序微调三个数据集时的灾难性遗忘程度。提供实验运行脚本 forgetting.py、统计分析脚本 analysis.py、Colab notebook，并附已冻结的实验协议、多组运行结果文件与复现命令；所有评估集与种子设定固定以保证可复现。适合需要复现该实验或查看结果的读者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FFT 与 LoRA 在顺序微调下的遗忘量（ΔF）对比，含 3 个种子重复
- 提供可复现实验协议：固定评估集、SHA-256 校验、可中断续跑
- analysis.py 输出统计检验（McNemar、bootstrap CI、Holm 校正）与图表
- 含 Colab T4 与 RunPod 48 GB GPU 两种运行环境的命令

## 适用场景

- 复现 FFT 与 LoRA 遗忘对比实验
- 查看 0.5B/1.5B 模型各步骤的遗忘数据表
- 在自己的 GPU 上重跑顺序微调流程

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L8: Research Methods, Assignment 4 (experiment execution). Builds on the Assignment 3 pilot.
> L10: **Research question.** How does the degree of catastrophic forgetting differ between full
> L97: Manuscript: *Catastrophic Forgetting under Full Fine-Tuning and LoRA in Small LLMs: Sensitivity to the Evaluation P

## 星数曲线

```mermaid
xychart-beta
    title "astmirzhan/Catastrophic-Forgetting-Fft-vs-Lora 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a1695d2fc1ac` · [字段定义](../../DATASET.md)*
