# microsoft/MMdnn

⭐ 5,798 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/MMdnn) · 组织维护 · 中文 README

**深度学习模型跨框架转换与可视化工具集**

MMdnn（model management + deep neural network）是微软发布的跨框架深度学习模型管理工具：通过中间表示格式（protobuf 存网络结构、NumPy 存权重）在 Caffe、Keras、MXNet、TensorFlow、CNTK、PyTorch、ONNX、CoreML、DarkNet 之间转换模型，并生成代码片段简化后续重训练或推理。附带本地网络结构可视化器与预训练模型集合。安装方式为 pip 或打包了各框架的 Docker 镜像；TensorFlow 转换标注为实验性，DarkNet 仅支持作为源端，转换测试覆盖 ImageNet 系列 VGG/ResNet/MobileNet 等模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于中间表示（protobuf + NumPy）的跨框架模型转换，一条 mmconvert 命令完成
- 支持 Caffe/CNTK/CoreML/Keras/MXNet/ONNX/PyTorch/TensorFlow/DarkNet 九种框架
- 本地可视化器展示网络架构，附预训练模型集合
- 提供 TensorRT 推理加速与 Android/Serving 部署指南

## 适用场景

- 用一个框架训练的模型需要部署到另一个框架时做格式迁移
- 迁移学习前转换预训练权重并生成重训练代码
- 可视化查看模型网络结构辅助诊断
- 将模型部署到 Android 等其他平台前做框架适配

## 场景标签

 · 领域:深度学习工具/模型互操作

## 证据(README 行号)

> L7: MMdnn is a comprehensive and cross-framework tool to convert, visualize and diagnose deep learning (DL) models.
> L88: We provide a model converter to help developers convert models between frameworks through an intermediate represent
> L101: - TensorFlow (Experimental) (We highly recommend you read the README of TensorFlow first)

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/MMdnn 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5797 --> 5801
    line [5800, 5799, 5798, 5798]
```

2026-12-16 5,800 → 2026-12-26 5,798（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `16a8055a4193` · [字段定义](../../DATASET.md)*
