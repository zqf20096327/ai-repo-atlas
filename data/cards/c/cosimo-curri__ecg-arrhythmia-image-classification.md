# cosimo-curri/ecg-arrhythmia-image-classification

⭐ 6 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/cosimo-curri/ecg-arrhythmia-image-classification) · 个人维护

**高校科研原型：用 CNN 从 2D ECG 图像分类八类心律失常**

巴里理工大学课程研究原型，将 MIT-BIH 心律失常数据库中带注释的 ECG 片段经 WFDB 读取后渲染为 128×128 灰度图像，用 TensorFlow/Keras 训练六卷积层、八类 softmax 输出的 CNN 进行分类，输出加权/宏平均的 precision/recall/F1 与八类混淆矩阵。提供 Notebook 主流程、冒烟测试脚本与 uv 锁定依赖工作流；数据集与预训练权重不随仓库分发，需从 PhysioNet 下载。README 明确声明其非部署系统或临床诊断设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ECG 片段→128×128 灰度图像的转换与九裁剪增强流程
- 144 个 SHA-256 校验和验证下载的 MIT-BIH 记录完整性
- 基于 WFDB 注释的八类输出映射（含 VFW 波形事件类别）
- 记录级类别感知的数据划分与确定性分区

## 适用场景

- 复现基于 MIT-BIH 的 ECG 图像分类实验
- 作为远程心血管监测方向的课程研究参考
- 学习 ECG 信号到图像的预处理与 CNN 训练流程

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L1: # Classification of Cardiac Arrhythmias from 2D ECG Images in a Remote Monitoring System
> L3: A university research prototype that converts annotated electrocardiogram (ECG) segments into grayscale images and u
> L14: - Train a six-convolution, eight-output CNN with TensorFlow/Keras, or run a small-scale smoke experiment.

## 星数曲线

```mermaid
xychart-beta
    title "cosimo-curri/ecg-arrhythmia-image-classification 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-03 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ad652bb90ff8` · [字段定义](../../DATASET.md)*
