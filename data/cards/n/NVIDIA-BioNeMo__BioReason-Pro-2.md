# NVIDIA-BioNeMo/BioReason-Pro-2

⭐ 42 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/NVIDIA-BioNeMo/BioReason-Pro-2) · [官网](https://www.goodfire.com/research/building-stronger-biological-reasoning-models) · 组织维护

**预测蛋白质功能的推理 LLM：输入 ESM3 嵌入与注释输出 GO terms**

BioReason-Pro 2 是蛋白质功能预测模型及配套代码仓库：模型读取冻结 ESM3（layer 37）嵌入与生物上下文（物种、GO-GPT 预测、互作伙伴、可选 InterPro 特征），推理后输出功能描述与 GO terms。仓库提供推理脚本（predict.py）、评分（Fmax/IA 加权 Fmax/LLM judge/grounding 等指标）与训练流程（SFT 后 GRPO 强化学习，LLM-judge 奖励）。代码 MIT 许可，权重 OpenMDW-1.1。推理需一张 CUDA GPU（约 80 GB 显存）；SFT 训练数据未公开，无法完整复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态输入：ESM3 嵌入、GO 图编码器、可选结构文件与 InterPro 特征
- RL 模型（9B）与 SFT 模型（9B）均提供 HuggingFace 权重
- 评估含 CAFA 6 IA 加权 Fmax、LLM judge 五轴评分、grounding 检查
- GO-GPT GO term 预测器作为流水线组件随仓库提供

## 适用场景

- 对未知蛋白序列预测 GO 功能注释
- 在 CAFA 基准或自有标注数据上评估功能预测模型
- 复现强化学习训练流程（SFT 数据未公开）

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: Multimodal protein function prediction. A protein's ESM3 embedding and its biological context
> L16: features) go into one language model, which reasons about the protein and answers with its function
> L35: Prediction needs the inference environment (Setup), one CUDA GPU (inference fits one 80 GB

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-BioNeMo/BioReason-Pro-2 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 45
    line [8, 14, 20, 22, 25, 30, 34, 35, 36, 37, 39, 42, 42]
```

2026-11-26 8 → 2026-12-12 42（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9f0f6478682f` · [字段定义](../../DATASET.md)*
