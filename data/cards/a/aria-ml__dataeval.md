# aria-ml/dataeval

⭐ 23 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/aria-ml/dataeval) · [官网](https://dataeval.readthedocs.io) · 组织维护

**面向 AI 从业者的数据质量与偏移分析 Python 库**

DataEval 提供 image/video 数据集的分析工具，覆盖图像分类、目标检测与多目标跟踪任务的数据评估：重复样本检测、离群点识别、元数据偏倚（Balance/Diversity/Parity）、分布漂移与性能估计。输入支持 NumPy 数组或 MAITE 兼容数据集，并提供 PyTorch Dataset 的包装示例。安装方式包括 pip、uv、conda-forge、environment.yml 与 GitHub 源码。目标用户为数据科学家、开发者与 T&E 工程师，接受 JATIC/MAITE 生态的数据与模型对象。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 重复样本检测：按帧、段、整视频找出精确与近似副本
- Outliers/Balance/Diversity/Parity 等偏倚与分布评估器
- v1.2 支持视频跟踪数据集的层级元数据分析
- 兼容 MAITE 协议数据集，提供 PyTorch Dataset 包装路径

## 适用场景

- 训练前清理图像分类数据集中的重复与离群样本
- 评估目标检测数据的标注偏倚与类别平衡
- 监控部署后数据分布漂移对模型的影响

## 场景标签

 · 领域:机器学习/数据质量与评估工具

## 证据(README 行号)

> L14: The `dataeval` package provides a rigorous and reliable set of tools for developing
> L50: needed for deployment. DataEval provides AI practitioners with a library of
> L64: DataEval is intended to help data scientists, developers, and T&E engineers

## 星数曲线

```mermaid
xychart-beta
    title "aria-ml/dataeval 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-27 22 → 2026-12-26 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `06c107b5cc99` · [字段定义](../../DATASET.md)*
