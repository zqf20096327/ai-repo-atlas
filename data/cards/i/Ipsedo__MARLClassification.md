# Ipsedo/MARLClassification

⭐ 49 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Ipsedo/MARLClassification) · 个人维护

**复现多智能体强化学习图像分类研究的 PyTorch 库**

Mousavi et al. 2019 论文的 PyTorch 实现：多个智能体各自仅观察图像局部窗口，逐步移动、交换消息并对类别投票，训练采用 advantage actor-critic 与逐步奖励机制。提供 train/test/infer 命令行接口与 Python API，内置 MLflow 实验跟踪、6 个数据集的接入与下载脚本、检查点保存及智能体轨迹 GIF 可视化，附预训练模型与逐数据集评估结果。面向研究/科研用途，供复现实验与在其他数据集上扩展使用。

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

- 多智能体（可配置数量/步数/窗口大小）通过消息通信与投票完成图像分类
- 支持 2-D 图像与 3-D 体数据，六种数据集内置接入并附下载脚本
- train/test/infer CLI 与 Python API，MLflow 实验跟踪与检查点
- 提供 MNIST 等数据集的预训练模型与精度/召回评估结果表

## 适用场景

- 复现多智能体强化学习图像分类论文实验
- 在新数据集上试验 MARL 分类方法（注册新数据集与 CNN）
- 可视化智能体在图像上的探索轨迹用于研究分析
- 用已发布模型对自己的图像做推理并绘制智能体窗口

## 场景标签

`多智能体` `强化学习` `科研工具` `模型训练` · 领域:Agent 开发

## 证据(README 行号)

> L10: PyTorch implementation of **multi-agent image classification by reinforcement learning**
> L12: window of the image move it across the image, exchange messages, and vote on the class.
> L29: advantage actor-critic on the discounted returns of $r$, the vote by a cross-entropy at every step.

## 星数曲线

```mermaid
xychart-beta
    title "Ipsedo/MARLClassification 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-21 49 → 2026-12-20 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5961410197c1` · [字段定义](../../DATASET.md)*
