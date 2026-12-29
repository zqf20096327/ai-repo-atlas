# eladlaor/hallucinations-math-lab

⭐ 181 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/eladlaor/hallucinations-math-lab) · [官网](https://huggingface.co/eladlaor/SEP-gemma-4-E2B-it) · 个人维护 · 中文 README

**面向研究者的开源模型幻觉检测方法评测实验场**

以研究实验场形式实现并评测三类幻觉检测方法：Semantic Entropy（对 N 次采样答案按含义聚类后计算熵）、Semantic Entropy Probe（读取生成前隐藏状态的逻辑回归探针）与 Predictive Entropy 基线，并用 AUROC 在 TriviaQA 题目上对比信号质量。README 报告在 gemma-4-E2B-it 上探针以单次前向传播取得 0.810 AUROC。本地演示无需 GPU 与 LLM，仅下载 1.6 GB 的 DeBERTa-MNLI 含义判定模型；训练与运行目标模型需 Hugging Face 或 Vertex AI。仅适用于开放权重模型与事实类短答案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 SE/SEP/PE 三种检测器并给出 AUROC 对比基准
- SEP 探针在生成前单次前向传播即可输出预测（89% 命中率）
- 已发布 gemma-4-E2B-it 探针到 Hugging Face Hub，含校准数据集
- 本地 web/CLI 演示无需 GPU 与 LLM

## 适用场景

- 评测不同不确定性检测方法在开放权重模型上的表现
- 用已训练探针在生成前预测模型是否会幻觉
- 基于不一致分数决定何时升级到更强模型或检索

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Ask a model the same question n times. If it knows the answer, the n answers
> L9: Entropy** turns this concept into a continuous measurement, and this repo evaluates how well
> L10: that number can catch hallucinations in open-weight models (compared to other types of detectors).

## 星数曲线

```mermaid
xychart-beta
    title "eladlaor/hallucinations-math-lab 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 5 --> 198
    line [21, 62, 182, 180, 179, 180, 181, 180, 179, 180, 181, 180, 181, 181]
```

2026-11-30 21 → 2026-12-29 181（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2be47e15990f` · [字段定义](../../DATASET.md)*
