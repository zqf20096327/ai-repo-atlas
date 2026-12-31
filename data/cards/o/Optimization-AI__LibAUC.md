# Optimization-AI/LibAUC

⭐ 325 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Optimization-AI/LibAUC) · [官网](https://libauc.org/) · 组织维护

**面向非平衡数据/排序/对比学习的 PyTorch X-risk 优化库**

基于 PyTorch 的深度学习库，提供直接优化 AUROC、AUPRC/AP、partial AUC、NDCG、top-K NDCG 及全局对比损失的损失函数与优化器（如 AUCMLoss+PESG），覆盖非平衡分类、学习排序和表示学习三类任务。v2.0 加入 LibAUC Trainer、全优化器分布式训练、Hugging Face 模型集成与断点续训。通过 pip 或源码安装，附 CPU 合成数据快速上手示例与文档教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 AUROC/AUPRC/partial AUC 代理损失的统一优化框架
- 配套专用优化器（PESG、SOPAs 等）与训练流程
- LibAUC Trainer 支持分布式训练与断点续训
- 含 CheXpert、Melanoma 等医疗影像与表格数据教程示例

## 适用场景

- 训练类别高度不平衡的医学影像分类模型
- 直接优化 NDCG 的排序任务
- 用全局对比损失做自监督表示学习
- CPU 上无 GPU 快速验证 AUC 优化流程

## 场景标签

 · 领域:机器学习/优化算法库

## 证据(README 行号)

> L47: LibAUC offers an easier way to directly optimize commonly-used performance measures and losses with user-friendly A
> L66: >>> #import our loss and optimizer

## 星数曲线

```mermaid
xychart-beta
    title "Optimization-AI/LibAUC 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-18", "2026-12-31"]
    y-axis "stars" 322 --> 326
    line [323, 324, 325, 325]
```

2026-12-01 323 → 2026-12-31 325（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c9106410ab65` · [字段定义](../../DATASET.md)*
