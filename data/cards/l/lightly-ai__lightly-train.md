# lightly-ai/lightly-train

⭐ 1,757 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/lightly-ai/lightly-train) · [官网](https://docs.lightly.ai/train) · 组织维护

**视觉模型训练框架：预训练/微调/蒸馏一站式**

LightlyTrain 是一个面向计算机视觉模型开发的 Python 训练框架，覆盖从在无标注数据上预训练 DINOv2/v3 基础模型，到在检测/分割任务上微调 transformer 与 YOLO 模型，再到蒸馏的流程。提供自有的 LTDETR/LTDETRv2 检测与实例分割模型家族、基于 EoMT 的语义/全景分割训练，以及 Depth Anything V2/V3 深度估计推理模型；支持 ONNX Runtime/TensorRT 导出。通过 pip 安装，Python 3.8+，支持 Windows/Linux/macOS。商业使用需另行申请商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 DINOv2/v3 预训练、微调与蒸馏工作流
- 提供 LTDETR/LTDETRv2 检测与实例分割模型家族及 EoMT 分割训练
- 支持 ONNX/TensorRT 导出（含 FP16）用于边缘部署
- 提供 Depth Anything V2/V3 单目深度推理模型

## 适用场景

- 在自有无标注数据上预训练视觉基础模型
- 训练目标检测/实例分割/语义分割模型并导出部署
- 将 DINOv2/v3 知识蒸馏到 YOLO 等小型模型用于边缘设备
- 运行单目深度估计推理

## 场景标签

`目标检测` `微调` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L16: LightlyTrain is the leading framework for transforming your data into state-of-the-art
> L18: pretraining DINOv2/v3 vision foundation models on your unlabeled data to fine-tuning
> L88: pip install lightly-train

## 星数曲线

```mermaid
xychart-beta
    title "lightly-ai/lightly-train 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 1741 --> 1759
    line [1744, 1745, 1742, 1745, 1746, 1748, 1749, 1751, 1752, 1753, 1754, 1755, 1756, 1755, 1757, 1758, 1757, 1757]
```

2026-11-24 1,744 → 2026-12-23 1,757（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `52d8a7612888` · [字段定义](../../DATASET.md)*
