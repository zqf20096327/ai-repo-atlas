# eladlaor/hallucinations-math-lab

⭐ 182 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/eladlaor/hallucinations-math-lab) · [官网](https://huggingface.co/eladlaor/SEP-gemma-4-E2B-it) · 个人维护

**面向研究者的 LLM 幻觉检测实验场：评测语义熵方法**

研究型 playground：对同一问题采样 N 个回答，用 NLI 模型（DeBERTa-MNLI）按含义聚类计算 Semantic Entropy，评测其与 Predictive Entropy、Semantic Entropy Probe 等检测器在开放权重模型（gemma）上识别幻觉的效果。提供 Web demo 与 CLI 两种使用方式；按熵阈值将高不确定性问题升级给更强的 judge 模型（Gemini on Vertex AI）。demo 模式无需 GPU 与 LLM，仅下载 1.6GB 含义检查模型；已发布可从 Hugging Face 加载的 SEP probe。MIT 许可，要求 Python 3.12–3.13，以 uv 安装。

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

- 实现 Semantic Entropy、Predictive Entropy、SEP 三种检测器并给出 AUROC 对比
- SEP probe 单次前向传播即可近似 SE 的排序能力
- 高熵问题可升级给 Vertex AI 上的 Gemini judge
- 已发布 gemma-4-E2B-it 的 SEP probe 与校准数据集到 Hugging Face Hub

## 适用场景

- 在自建模型答案上评测幻觉检测器的效果
- 用语义熵分数决定何时升级问题到更强模型或检索
- 基于隐藏状态 probe 在生成前预测幻觉风险

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L7: Ask a model the same question n times. If it knows the answer, the n answers
> L9: Entropy** turns this concept into a continuous measurement, and this repo evaluates how well
> L10: that number can catch hallucinations in open-weight models (compared to other types of detectors).

## 星数曲线

```mermaid
xychart-beta
    title "eladlaor/hallucinations-math-lab 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5 --> 198
    line [21, 62, 182, 182]
```

2026-11-30 21 → 2026-12-04 182（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6411f147508b` · [字段定义](../../DATASET.md)*
