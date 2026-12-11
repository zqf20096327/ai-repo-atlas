# zhao62/Adaptively-Parametric-ReLU

⭐ 16 · Python · 推送 2026-12-08 · [GitHub](https://github.com/zhao62/Adaptively-Parametric-ReLU) · [官网](https://zhao62.github.io/Adaptively-Parametric-ReLU/) · 个人维护 · 中文 README

** ResNet-APReLU 故障诊断论文的官方代码与免费全文**

IEEE TIE 2021 论文的官方实现仓库：APReLU 是一种动态激活函数，通过正负双分支全局平均池化与子网络估计样本级、通道级负斜率，替换残差块中的标准 ReLU。提供两个脚本：Keras/TensorFlow 版在 CIFAR-10 上做图像分类，TFLearn 版对应振动信号故障诊断。README 附作者手稿免费 PDF、方法图解、PHM 2009 数据集实验要点与引用信息；未给出安装与运行步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APReLU 按输入样本自适应学习通道级负斜率（α∈(0,1)）
- 提供 Keras（CIFAR-10）与 TFLearn 两个实现脚本
- drop-in 替换残差块中的标准 ReLU，保持张量维度不变
- 附作者手稿免费 PDF 与 BibTeX 引用信息

## 适用场景

- 变转速变载荷下的振动信号故障诊断研究
- 在图像分类/时序任务中实验自适应激活函数
- 复现论文实验或作为 PHM 研究的代码参考

## 场景标签

 · 领域:工业智能/PHM 故障诊断

## 证据(README 行号)

> L20: The **Adaptively Parametric ReLU (APReLU)** is a dynamic activation function that performs signal-dependent nonline
> L22: * `ResNet_APReLU_Keras_Cifar10.py`: TensorFlow / Keras implementation of ResNet-APReLU applied to image classificat
> L31: In deep learning-based **Prognostics and Health Management (PHM)**, vibration signals collected under the same heal

## 星数曲线

```mermaid
xychart-beta
    title "zhao62/Adaptively-Parametric-ReLU 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-29 16 → 2026-12-11 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5c23cbb125fa` · [字段定义](../../DATASET.md)*
