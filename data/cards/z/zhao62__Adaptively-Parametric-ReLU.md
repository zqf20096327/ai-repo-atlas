# zhao62/Adaptively-Parametric-ReLU

⭐ 16 · Python · 推送 2026-12-08 · [GitHub](https://github.com/zhao62/Adaptively-Parametric-ReLU) · [官网](https://zhao62.github.io/Adaptively-Parametric-ReLU/) · 组织维护 · 中文 README

**故障诊断论文 ResNet-APReLU 的官方实现：给研究者复现**

论文《Deep Residual Networks with Adaptively Parametric Rectifier Linear Units for Fault Diagnosis》（IEEE TIE 2021）的官方代码与作者手稿。提供 APReLU 动态激活函数模块：对每个输入样本经双分支上下文提取与子网络估计逐通道负斜率，直接替换残差块中的标准 ReLU。附 CIFAR-10 图像分类与 TFLearn 两个脚本实现，面向 PHM/故障诊断研究者。README 未给出安装与运行说明，仅提供 PDF 下载、方法图示、关键结论、引用条目与联系方式。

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

- APReLU 逐通道自适应负斜率的 Keras/TFLearn 实现
- Drop-in 模块可直接替换残差块内标准 ReLU
- 提供论文免费作者手稿 PDF 与引用 BibTeX

## 适用场景

- 复现变转速变载荷下振动信号故障诊断实验
- 在自己的残差网络中接入 APReLU 激活模块
- 在 CIFAR-10 上验证 APReLU 用于图像分类

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L19: ## 💻 Code Implementation
> L23: * `ResNet_APReLU_Keras_Cifar10.py`: TensorFlow / Keras implementation of ResNet-APReLU applied to image classificat
> L45: 2. **Input-Dependent Slope Estimation (`α`):** The concatenated descriptors pass through an embedded sub-network (`

## 星数曲线

```mermaid
xychart-beta
    title "zhao62/Adaptively-Parametric-ReLU 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7506f0f1c2de` · [字段定义](../../DATASET.md)*
