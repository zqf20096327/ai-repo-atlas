# Ipsedo/MARLClassification

⭐ 49 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Ipsedo/MARLClassification) · 个人维护

**用多智能体强化学习做图像分类的 PyTorch 研究实现**

复现 Mousavi 等人 2019 年多智能体图像分类方法的 PyTorch 库：多个智能体各自只观察图像的局部窗口，逐步移动、交换消息，并在最后一步对类别投票。基于 belief/action 双 LSTM 与 A2C 训练，提供 train/test/infer 命令行接口与 Python API，内置六个数据集的下载脚本、MLflow 实验跟踪、检查点与轨迹 GIF 输出，附已发布的 MNIST 等模型与评测结果。面向研究者在自定义数据上训练或推理。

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

- 多智能体局部观察+消息通信+投票的分类机制（A2C 训练）
- 智能体数、步数、窗口尺寸、动作集均可从命令行配置
- 六个数据集内置接线并提供下载脚本，附已发布模型
- MLflow 实验跟踪、混淆矩阵与轨迹 GIF 输出

## 适用场景

- 在遥感/MRI 等数据集上训练多智能体强化学习分类模型
- 用已发布 MNIST 模型对自己的图片推理并可视化智能体轨迹
- 研究多智能体通信与强化学习的可复现实验基线

## 场景标签

`多智能体` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L10: PyTorch implementation of **multi-agent image classification by reinforcement learning**
> L12: window of the image move it across the image, exchange messages, and vote on the class.
> L28: Each agent is rewarded at every step by how much its prediction beats a uniform guess,

## 星数曲线

```mermaid
xychart-beta
    title "Ipsedo/MARLClassification 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-27 49 → 2026-12-26 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b9e27b747d38` · [字段定义](../../DATASET.md)*
