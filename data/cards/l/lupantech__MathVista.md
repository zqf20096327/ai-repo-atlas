# lupantech/MathVista

⭐ 368 · Jupyter Notebook · CC-BY-SA-4.0 · 推送 2026-12-25 · [GitHub](https://github.com/lupantech/MathVista) · [官网](https://mathvista.github.io/) · 组织维护

**面向研究者评测模型视觉数学推理能力的基准数据集**

MathVista 是论文 MathVista 的配套数据、代码与评测资源，用于评估基础模型在视觉语境下的数学推理。基准含 6,141 个样例，来自 28 个现有多模态数学数据集及 3 个新建数据集（IQTest、FunctionQA、PaperQA）。提供 HuggingFace 数据集下载、数据可视化工具、排行榜提交流程与多模态/思维链/程序思维等评测脚本。2023 年 10 月对 12 个基础模型做了定量评测， leaderboard 持续更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6,141 个样例来自 28 个多模态数据集与 3 个新建数据集
- 提供 HuggingFace 数据集下载与数据可视化工具
- 支持思维链、程序思维等多种评测管线与模型评测脚本
- 排行榜支持 testmini 与 test 子集结果提交

## 适用场景

- 评测多模态模型在视觉数学推理任务上的准确率
- 将模型结果提交至 MathVista 排行榜对比
- 可视化探索基准数据集的样例分布

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: Code for the Paper "MathVista: Evaluating Mathematical Reasoning of Foundation Models in Visual Contexts".
> L85: **Large Language Models (LLMs)** and **Large Multimodal Models (LMMs)** exhibit impressive problem-solving skills i
> L39: - 🔮 Evaluations on MathVista

## 星数曲线

```mermaid
xychart-beta
    title "lupantech/MathVista 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-14", "2027-01-02"]
    y-axis "stars" 366 --> 369
    line [367, 368, 368]
```

2026-12-03 367 → 2027-01-02 368（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a43e6b1173a0` · [字段定义](../../DATASET.md)*
