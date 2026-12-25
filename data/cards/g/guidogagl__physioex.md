# guidogagl/physioex

⭐ 35 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/guidogagl/physioex) · [官网](https://guidogagl.github.io/physioex/) · 个人维护

**面向睡眠分期研究者的可解释深度学习训练与评估库**

PhysioEx 是一个基于 PyTorch 的 Python 库，用于可解释的睡眠分期：提供 21 个睡眠数据集的统一读取与懒式预处理缓存、经典分期架构的统一接口与预训练权重加载、命令行与 Python 的训练/微调/测试流程、嵌入提取与线性探测，以及梯度归因、概念/原型方法和 LRP 等可解释性方法。模型包（如 physioex-zoo）通过 entry points 插入；2.x 中部分架构已标记弃用，2.2.0 移除了部分模型并迁往 zoo 包。面向睡眠研究与深度学习可解释性研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读取 21 个睡眠数据集的原始记录，预处理懒式按通道执行并缓存到磁盘
- 提供 Saliency、Integrated Gradients、LRP 等多种归因与可解释方法及守恒诊断
- 训练/评估支持 Python API 与 CLI（train/finetune/test_model）
- 整夜信号、睡眠图与归因可视化，可导出为离线可缩放 HTML 或 MNE

## 适用场景

- 训练和评估睡眠分期模型而无需重复实现经典架构
- 对预训练睡眠编码器做嵌入提取与线性探测
- 对 EEG/心呼吸信号做整夜分期并可视化归因结果
- 在多个公开睡眠数据集上复现已发表模型结果

## 场景标签

`微调` `模型训练` `科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **PhysioEx (Physiological Signal Explainer)** is a Python library for explainable sleep staging with deep learning.
> L15: PhysioEx provides a standard, reproducible way to train and evaluate
> L29: - **Explainability.** Gradient-based attribution (Saliency, Input×Gradient,

## 星数曲线

```mermaid
xychart-beta
    title "guidogagl/physioex 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-22", "2026-12-25"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-11-26 31 → 2026-12-25 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1eae16ae2006` · [字段定义](../../DATASET.md)*
