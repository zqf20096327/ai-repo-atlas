# Lornatang/srcnn

⭐ 152 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Lornatang/srcnn) · 个人维护

**用 PyTorch 实现 SRCNN 算法进行图像超分辨率放大**

基于 PyTorch 的 SRCNN（超分辨率卷积神经网络）框架：将图像按 2×/3×/4× 放大，采用 Dong 等人论文的 9-5-5 网络（64/32 特征通道），双三次上采样后重建 BT.601 亮度并保留色度。提供 CLI（predict/evaluate/train/download）与 Python API（Predictor/evaluate/train），支持 FP16 CUDA 推理、分块处理大图、批量处理同尺寸图像、多 GPU 分布式训练与断点续训，权重经 SHA-256 校验下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2×/3×/4× 三种放大倍数的预训练生成器权重（v1.0.0）
- CLI 覆盖预测、评测、训练、权重下载（SHA-256 校验）
- 多 GPU 分布式训练（torchrun）与断点续训
- 在 Set5/Set14/BSD200 上给出实测 PSNR/SSIM 基准结果

## 适用场景

- 将低分辨率图片放大 2×/3×/4×
- 复现论文中 SRCNN 在 Set5/Set14/BSD200 的评测结果
- 在自己的数据集上训练或微调不同倍率的 SRCNN 模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Upscale images by 2×, 3× or 4× with SRCNN in PyTorch. The 9-5-5 network from [Dong et al.][paper] uses
> L31: Prediction uses FP16 on CUDA and FP32 on CPU. Select a device with `--device cpu` or `--device cuda:1`.

## 星数曲线

```mermaid
xychart-beta
    title "Lornatang/srcnn 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 151 --> 153
    line [152, 152]
```

2026-12-31 152 → 2027-01-01 152（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0b22092c97d6` · [字段定义](../../DATASET.md)*
