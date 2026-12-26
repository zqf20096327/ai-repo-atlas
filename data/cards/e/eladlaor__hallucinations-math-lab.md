# eladlaor/hallucinations-math-lab

⭐ 180 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/eladlaor/hallucinations-math-lab) · [官网](https://huggingface.co/eladlaor/SEP-gemma-4-E2B-it) · 个人维护

**研究型实验场：用语义熵等检测开放权重模型的幻觉**

实现并评估 Farquhar/Kossen 等论文中的幻觉检测方法：对同一问题采样 N 个回答，用 DeBERTa-MNLI 按含义聚类计算语义熵（SE），并与预测熵（PE）、语义熵探针（SEP）按 AUROC 对比。已在 gemma-4-E2B-it 上用 TriviaQA 1000+ 题给出基准结果；超过阈值的题目默认升级交给 Vertex AI 上的 Gemini 判定。演示模式无需 GPU 与 LLM；SEP 探针发布在 Hugging Face Hub。仅适用于事实型短回答与开放权重模型。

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

- 三种检测器（SE/PE/SEP）在 1000+ TriviaQA 题上的 AUROC 对比
- NLI（DeBERTa-MNLI）含义聚类计算语义熵，演示模式无需 GPU 与 LLM
- SEP 探针发布于 Hugging Face Hub（eladlaor/SEP-gemma-4-E2B-it）
- 可配置升级策略：强模型判定或补充检索

## 适用场景

- 评估不同检测器在我的模型回答上抓幻觉的效果
- 给低置信回答配置升级流程（强模型或检索）
- 复现或扩展语义熵/SEP 相关研究

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Ask a model the same question n times. If it knows the answer, the n answers
> L9: Entropy** turns this concept into a continuous measurement, and this repo evaluates how well
> L24: On `google/gemma-4-E2B-it`, over 1000 held-out TriviaQA questions, the model

## 星数曲线

```mermaid
xychart-beta
    title "eladlaor/hallucinations-math-lab 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 198
    line [21, 62, 182, 180, 179, 180, 181, 180, 179, 180, 181, 180, 180]
```

2026-11-30 21 → 2026-12-26 180（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `34d71808325f` · [字段定义](../../DATASET.md)*
