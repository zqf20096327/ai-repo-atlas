# Ebimsv/Facial_Age_estimation_PyTorch

⭐ 89 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/Ebimsv/Facial_Age_estimation_PyTorch) · 个人维护 · 中文 README

**基于 PyTorch 的人脸图像年龄估计训练与部署流水线**

该项目提供从人脸图像估计年龄的完整流水线：训练（5 种 backbone、L1+方差分布损失、AMP 混合精度、断点续训）、评估（MAE/CS@5、按年龄组/性别/族裔的偏差分析）、单图推理与 Gradio 演示，并支持导出 TorchScript 与 ONNX。默认使用 UTKFace 数据集，提供托管下载脚本与去重后的数据划分协议；CPU 亦可运行。基准表尚未填入新模型结果，历史权重仅为验证记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 种 backbone：MobileNetV3-Large、EfficientNet-B0/B3、ResNet-50、ViT-S/14 DINOv2
- L1+方差分布损失、AMP+AdamW、OneCycleLR 与断点续训
- TorchScript 与 ONNX 动态 batch 导出
- 按年龄组/性别/族裔的逐 epoch 偏差分析，377 个测试

## 适用场景

- 上传照片预测年龄并查看概率分布
- 在 UTKFace 等数据集上训练和复现年龄估计实验
- 将年龄估计模型导出为 TorchScript/ONNX 用于部署
- 分析模型在不同年龄组、性别、族裔上的偏差

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Production-ready deep learning pipeline for estimating age from face images.**
> L27: - 🖥️ **Gradio demo** — upload a photo → see predicted age + full probability distribution
> L163: This project uses the **UTKFace** dataset — 20,000+ face images labelled with age (0–116), gender, and ethnicity.

## 星数曲线

```mermaid
xychart-beta
    title "Ebimsv/Facial_Age_estimation_PyTorch 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-18", "2026-12-01"]
    y-axis "stars" 87 --> 90
    line [88, 89, 88, 89, 89]
```

2026-10-29 88 → 2026-12-01 89（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2ebb3e1d7b0f` · [字段定义](../../DATASET.md)*
