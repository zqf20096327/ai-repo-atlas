# ultralytics/mnist

⭐ 81 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ultralytics/mnist) · [官网](https://ultralytics.com) · 组织维护

**在 MNIST 上试验 CNN、ResNet 等架构的 PyTorch 沙盒**

Ultralytics 维护的 MNIST 实验沙盒仓库，提供在 MNIST 数字数据集上训练与测试不同神经网络架构的代码。默认脚本 train.py 以打包的 .mat 数据训练 ConvNetb 20 个 epoch，另提供 train_resnet.py、train_sandd.py、train_xview_classes.py 等实验入口。依赖 numpy/scipy/torch/torchvision/opencv-python/h5py/tqdm，Python 3.7+，通过 pip 安装 requirements.txt 后即可运行。以 AGPL-3.0 许可开源，商业用途需企业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认脚本训练 ConvNetb 20 epochs，使用打包的 MNIST .mat 数据
- 提供 train_resnet.py、train_sandb.py、train_xview_classes.py 等多个实验入口
- h5py 支持 v7.3 .mat 文件读取

## 适用场景

- 在 MNIST 上训练和测试自定义卷积网络架构
- 运行 ResNet 等架构的入门实验
- 学习 PyTorch 训练流程的沙盒环境

## 场景标签

 · 领域:机器学习/计算机视觉实验

## 证据(README 行号)

> L14: The repository at https://github.com/ultralytics/mnist is our dedicated playground for the MNIST dataset. 🖐 This re
> L39: The default script trains `ConvNetb` for 20 epochs using the bundled `data/MNISTtrain.mat` and `data/MNISTtest.mat`

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/mnist 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-17"]
    y-axis "stars" 73 --> 82
    line [75, 74, 75, 78, 79, 81, 81]
```

2026-11-18 75 → 2026-12-17 81（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7bd72aceb9b1` · [字段定义](../../DATASET.md)*
