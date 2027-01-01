# DEVILENMO/Unsupervised-Defect-Detection-Project-Based-on-VAE-GAN-Architecture

⭐ 90 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/DEVILENMO/Unsupervised-Defect-Detection-Project-Based-on-VAE-GAN-Architecture) · 个人维护 · 中文 README

**面向质检场景的 VAE-CycleGAN 无监督图像缺陷检测实现**

基于 VAE-CycleGAN 的图像重建式无监督缺陷检测项目：VAE 生成器学习重建正常图像，PatchGAN 判别器提供局部对抗反馈，并将循环重建改为 A→B→C 的两次重建以增强对含异常图像的处理；用 Segment Anything 自动分割目标、MAML 元学习提供冷启动权重。训练离线完成后推理只需单张待检图，输出缺陷掩码、四联对比图与 SSIM 分数。仅提供源码运行方式，需自行下载 1.2 GB SAM 权重并先用正常样本训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无监督学习，无需标注异常数据
- SAM 自动分割目标，segment_anything 库随仓库内置
- 修改后的循环重建（A→B→C）处理含异常图像
- MAML 元学习生成冷启动权重以缓解过拟合

## 适用场景

- 没有缺陷标注数据时检测 PCB 等图像中的缺陷
- 对批量图片生成缺陷掩码与重建对比图
- 用少量正常样本训练后筛选异常样本

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: 本项目实现了一种基于 VAE-CycleGAN 的图像重建无监督缺陷检测算法。该算法结合了变分自编码器 (VAE) 和 CycleGAN 的优势，无需标注数据即可检测图像中的缺陷/异常。
> L73: Python 3.10+ (verified on 3.13) with PyTorch 2.x. An NVIDIA GPU is strongly recommended (SAM ViT-L plus the 1792-ch
> L145: A lower SSIM score (printed to console and shown in the figure title) means more severe anomalies.

## 星数曲线

```mermaid
xychart-beta
    title "DEVILENMO/Unsupervised-Defect-Detection-Project-Based-on-VAE-GAN-Architecture 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 89 --> 92
    line [90, 91, 90, 90]
```

2026-12-03 90 → 2027-01-01 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a1d7c71dfda8` · [字段定义](../../DATASET.md)*
