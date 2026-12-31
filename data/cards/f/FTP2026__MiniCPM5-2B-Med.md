# FTP2026/MiniCPM5-2B-Med

⭐ 5 · 推送 2026-12-27 · [GitHub](https://github.com/FTP2026/MiniCPM5-2B-Med) · [官网](https://huggingface.co/freedomking/MiniCPM5-2B-Med) · 组织维护 · 中文 README

**面向研究者的中英双语医疗问答小模型（2B）**

基于 OpenBMB MiniCPM5-2B 微调得到的医疗问答模型，支持中英文单轮与多轮对话。训练分两阶段：先以 LLaMA-Factory 对 21,836 条医疗样本做全参数监督微调，再用 DAPO 强化学习（动态采样、HuatuoGPT-3-Grader-8B 做开放题评分）。BF16 全量权重约 4.69 GiB，可通过 Transformers 直接加载并使用原生对话模板。官方声明仅供研究与教育，不可直接用于诊断、开药或急诊分诊。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全参数 SFT（LLaMA-Factory，21,836 条医疗样本）+ DAPO 强化学习
- BF16 权重约 4.69 GiB，Transformers 直接加载原生 chat template
- HealthBench-Hard/Professional 上较基线提升 24.38/22.71 分
- 开放题采用 rubric 评分，选择题对照答案键

## 适用场景

- 研究小模型在中英双语医疗问答上的推理表现
- 构建多轮医疗咨询对话研究实验
- 复现或扩展医疗模型的两阶段训练流程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: **MiniCPM5-2B-Med** is a compact language model for medical question answering in English and Chinese. FTP2026 adapt
> L74: This model is for research and education. It can give inaccurate or incomplete answers. Do not use its output for d

## 星数曲线

```mermaid
xychart-beta
    title "FTP2026/MiniCPM5-2B-Med 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2026-12-31 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `32349d8b0c9e` · [字段定义](../../DATASET.md)*
