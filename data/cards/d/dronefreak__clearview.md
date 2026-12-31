# dronefreak/clearview

⭐ 15 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/dronefreak/clearview) · [官网](https://huggingface.co/spaces/dronefreak/clearview-derain-demo) · 个人维护

**给开发者的 PyTorch 图像去雨模型库与训练工具**

提供图像去雨（image deraining）的完整 PyTorch 实现：包含 10 种架构（Restormer、NAFNet、UNet、ResNet-UNet 等）的训练与推理代码，在 5 个混合真实/合成雨数据集（共 34,264 对）上训练，并提供 PSNR/SSIM 基准结果。通过 clearview-inference/clearview-train/clearview-evaluate 三个 CLI 支持单图、目录、视频推理与单 GPU 训练、断点续训。权重发布在 Hugging Face，另有在线 Demo。视频去雨无时序一致性项，可能存在帧间闪烁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 种架构共享同一混合域训练配方与混合验证集选点
- 支持单图/目录/视频三种输入的推理 CLI
- 5 源混合训练数据，真实数据 2 倍过采样
- 支持自定义 rainy/clean 图像对数据集与多源混合配置

## 适用场景

- 去除单张照片中的雨痕
- 批量处理一个文件夹的雨天图像
- 在自己的雨数据集上训练去雨模型并评测

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L1: # 🌧️ ClearView: Neural Image Deraining
> L43: `clearview-inference` handles a single image, a directory of images, or a video, matching input/output type automat

## 星数曲线

```mermaid
xychart-beta
    title "dronefreak/clearview 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `225db38cfd0d` · [字段定义](../../DATASET.md)*
