# vithursant/MagnetLoss-PyTorch

⭐ 218 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vithursant/MagnetLoss-PyTorch) · 个人维护

**深度度量学习 Magnet Loss 的 PyTorch 实现，供研究者训练嵌入模型**

对 ICLR 2016 论文 Metric Learning with Adaptive Density Discrimination（FAIR）中 Magnet Loss 的 PyTorch 实现。机制：按当前嵌入用 k-means++ 将每类划分为 K 个簇并周期性刷新索引，批次按损失加权采样种子簇加 M-1 个 impostor 簇，损失以簇均值与 sigma^2 计算；评估用 k 近簇（kNC）分类器。内置 MNIST/FashionMNIST/CIFAR-10 训练脚本，输出嵌入可视化、损失曲线与 checkpoint，附与论文公式直接对照的 pytest 测试。支持 CUDA/mps/CPU，Docker GPU 训练需 NVIDIA Container Toolkit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Magnet Loss 损失与 kNC 分类器实现，含与论文公式的对照测试
- 支持 MNIST/FashionMNIST/CIFAR-10 与 LeNet/VGG-16 网络
- 设备自动选择：CUDA、Apple Silicon（mps）或 CPU
- 输出嵌入可视化、损失曲线、历史 JSON 与 checkpoint

## 适用场景

- 在基准数据集上复现/实验深度度量学习方法
- 为分类任务训练低维嵌入表示
- 度量学习课程的代码教学示例

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: PyTorch implementation of the Magnet Loss for Deep Metric Learning, based on the following paper:
> L11: * **Cluster index.** Every class is split into `K` clusters with k-means++ on the current embedding of the whole tr
> L18: Requires Python 3.9 or newer and PyTorch 2.1 or newer (tested with Python 3.14, PyTorch 2.16 and torchvision 0.29).


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7dad7fd9e173` · [字段定义](../../DATASET.md)*
