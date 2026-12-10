# MaxTorop/DISCO

⭐ 15 · Jupyter Notebook · MIT · 推送 2026-11-30 · [GitHub](https://github.com/MaxTorop/DISCO) · [官网](https://openreview.net/pdf?id=c8AjdgdHnD) · 组织维护

**LLM steering 向量研究论文 DISCO 的实验代码库**

NeurIPS 2025 论文《DISCO: Disentangled Communication Steering for Large Language Models》的配套代码，作者来自东北大学。提出在注意力头的 query/value 表示空间中直接注入 steering 向量的方法，并在 LLaMA 3.1 8B 与 Gemma 2 9B 上与多种 steering 基线在 TruthfulQA 等数据集上评估。仓库以 Jupyter Notebook 提供判别性分析、多选评估与 GPT 评审实验；部分实验依赖 OpenAI API 且产生费用。DISCO.ipynb 尚标注 coming soon。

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

- 在注意力头 query/value 空间直接注入 steering 向量的方法实现
- 在 LLaMA 3.1 8B 与 Gemma 2 9B 上复现论文实验
- 提供判别性分析、TruthfulQA 多选/开放式评估等 Notebook
- 开放式与行为评估实验使用 GPT-4o 作为 judge

## 适用场景

- 复现 DISCO 论文的 steering 向量实验
- 对比 query/value 空间与注意力头输出的线性判别性
- 用 GPT judge 评估 steering 方法对 TruthfulQA 与行为倾向的影响

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: 🪩 DISCO: Disentangled Communication Steering for Large Language Models (NeurIPS 2025) 🪩
> L12: ## 📘 Abstract
> L55: - `Notebooks/0_Discriminability.ipynb` Shows linear discriminability results for query, value and attention head ou

## 星数曲线

```mermaid
xychart-beta
    title "MaxTorop/DISCO 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-10"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-10 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b976adb8db12` · [字段定义](../../DATASET.md)*
