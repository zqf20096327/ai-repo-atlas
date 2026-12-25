# Interactive-Active-AI/NextTransformer

⭐ 528 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**面向研究者的下一代 Transformer 架构统一框架与基准平台**

在同一数据（49.152B tokens ClimbMix）、相同训练 FLOPs 与相同评估点下训练与对比 65 种 Dense/MoE 架构方法（52 Dense、13 MoE），涵盖稀疏/线性注意力、循环深度、残差变体与混合模型；结果以文件化记录形式审计，并提供 Arena 平台供 AI agent 在同一协议下开展架构研究。以 PyPI 包提供 PyTorch 与 Hugging Face Transformers 双 API，权重托管在 Hugging Face Hub；完整训练路径面向 Linux + NVIDIA GPU 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 65 种 Dense/MoE 方法在 PyTorch 与 HF Transformers 中使用同一 ID
- 统一协议：相同数据/优化器/调度/评估，训练计算量偏差 ±1% 审计
- Arena v2 提供 MCP 工具、计量算力的 agent 研究环境
- observatory 提供学习曲线、排行榜、模型图谱与 model cards

## 适用场景

- 在统一算力预算下对比不同注意力/架构变体的语言模型表现
- 在自己的 PyTorch/HF 模型中复用 HC、mHC、AttnRes 等模块
- 让 agent 在同一基准协议下自主开展架构研究并提交结果

## 场景标签

`模型评测` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L79: NextTransformer 0.2.0 on PyPI includes **65 methods**
> L80: (52 Dense, 13 MoE). Each method has the same ID in **PyTorch** and **Hugging Face Transformers**.

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 495 --> 531
    line [498, 504, 506, 505, 508, 514, 516, 515, 516, 515, 519, 520, 522, 523, 518, 526, 525, 523, 526, 527, 528, 528]
```

2026-11-26 498 → 2026-12-25 528（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `255a912e492e` · [字段定义](../../DATASET.md)*
