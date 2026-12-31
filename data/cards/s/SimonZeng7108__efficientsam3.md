# SimonZeng7108/efficientsam3

⭐ 726 · Jupyter Notebook · 推送 2026-12-30 · [GitHub](https://github.com/SimonZeng7108/efficientsam3) · [官网](https://simonzeng7108.github.io/efficientsam3/) · 个人维护

**将 SAM3 蒸馏为轻量边缘模型，实现快速提示分割与跟踪**

EfficientSAM3 通过渐进式层次知识蒸馏，将 SAM3 的视觉编码器与文本编码器压缩为轻量学生模型（EV-M/RV-M/TV-M，89.2M-95.3M 参数，约为原模型的 10%），用于快速的可提示概念分割与跟踪；另提供仅替换文本编码器的 SAM3-LiteText 系列。面向在边缘设备部署分割模型的开发者与研究者，提供 HuggingFace 权重下载、git clone + pip 安装、COCO 等数据集评测脚本，并支持 ONNX/TensorRT 导出（CoreML 待完成）。Apache 2.0 许可，由布里斯托大学研究者主导。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 轻量全模型 EV-M/RV-M/TV-M，参数量较 ImageSAM3 缩小约 90%
- SAM3-LiteText 仅替换文本编码器为 MobileCLIP 变体
- 提供 ONNX/TensorRT 导出以支持跨平台部署
- 附带 COCO、DAVIS、SA-1B 等数据集下载脚本与评测脚本

## 适用场景

- 在边缘设备上运行提示式概念分割与视频目标跟踪
- 研究视觉/文本编码器知识蒸馏方法
- 在 COCO 等基准上评测轻量分割模型
- 导出 ONNX/TensorRT 部署到跨平台环境

## 场景标签

`目标检测` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # EfficientSAM3: Progressive Hierarchical Knowledge Distillation from SAM1, 2 and 3
> L29: EfficientSAM3 compresses both SAM3's vision encoder and text encoder into lightweight student models while maintain
> L54: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "SimonZeng7108/efficientsam3 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-31"]
    y-axis "stars" 716 --> 727
    line [717, 718, 719, 722, 723, 725, 726, 726]
```

2026-12-02 717 → 2026-12-31 726（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `659dce1283c0` · [字段定义](../../DATASET.md)*
