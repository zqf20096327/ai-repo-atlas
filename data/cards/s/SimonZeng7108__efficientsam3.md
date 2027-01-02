# SimonZeng7108/efficientsam3

⭐ 725 · Jupyter Notebook · 推送 2026-12-31 · [GitHub](https://github.com/SimonZeng7108/efficientsam3) · [官网](https://simonzeng7108.github.io/efficientsam3/) · 个人维护

**将 SAM3 蒸馏压缩为轻量模型的分割跟踪库**

通过渐进式分层知识蒸馏，将 SAM3 的视觉与文本编码器压缩为轻量学生模型（EV-M/RV-M/TV-M 等），用于快速的可提示概念分割与跟踪。提供模型动物园（HuggingFace 权重下载）、git clone + pip 源码安装、Python 构建与推理示例、本地 CPU 优先的 Gradio demo、COCO 等数据集评估脚本，以及 ONNX/TensorRT 导出。需要 Python 3.10+、PyTorch 2.0+，GPU 支持需 CUDA 11.8+。由布里斯托大学等机构研究者发布，Apache 2.0 许可。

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

- 3 个全模型（89.2M-95.3M 参数，较 ImageSAM3 缩小约 90%）与 6 个 SAM3-LiteText 变体
- 提供 ONNX 导出与 TensorRT engine 构建支持
- 本地 Gradio demo 支持 CPU 优先的概念分割
- 覆盖 COCO、DAVIS、SA-1B、SA-V 等数据集的评估脚本

## 适用场景

- 在边缘设备或资源受限环境运行可提示概念分割
- 对图像/视频中的概念进行分割与跟踪
- 用 COCO 等基准评估蒸馏后模型的分割质量
- 导出 ONNX/TensorRT 做跨平台部署

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L1: # EfficientSAM3: Progressive Hierarchical Knowledge Distillation from SAM1, 2 and 3
> L30: EfficientSAM3 compresses both SAM3's vision encoder and text encoder into lightweight student models while maintain
> L55: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "SimonZeng7108/efficientsam3 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 717 --> 727
    line [718, 719, 722, 723, 725, 726, 725, 725]
```

2026-12-04 718 → 2027-01-02 725（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6281a825e009` · [字段定义](../../DATASET.md)*
