# DEVILENMO/Unsupervised-Defect-Detection-Project-Based-on-VAE-GAN-Architecture

⭐ 91 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/DEVILENMO/Unsupervised-Defect-Detection-Project-Based-on-VAE-GAN-Architecture) · 个人维护 · 中文 README

**无标注数据下检测图像缺陷的 VAE-CycleGAN 工具**

基于 VAE-CycleGAN 的无监督缺陷检测实现：VAE 生成器学习重建正常图像，PatchGAN 判别器提供局部反馈，作者修改了循环重建过程（A→B→C 级联）以增强对含异常图像的处理。流程为 SAM 自动切割目标、人工筛选正常样本、训练 VAE-GAN、推理时输出缺陷掩码与四联对比图并打印 SSIM 分数。另含 MAML 元学习冷启动脚本。需自行下载约 1.2 GB 的 SAM ViT-L 权重，CPU 可运行但速度慢。中英双语 README，面向需要无标注异常检测的开发者与工业检测场景。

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
- SAM 自动图像分割 + 人工筛选构建训练集
- 修改的循环重建过程（A→B→C）处理含异常图像
- 支持 MAML 元学习生成冷启动权重

## 适用场景

- 没有缺陷标注数据时检测 PCB 等图像的异常区域
- 对批量产品照片生成缺陷掩码与对比图
- 训练自定义领域的重建式异常检测模型

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: This project implements an unsupervised defect detection algorithm based on VAE-CycleGAN for image reconstruction. T
> L9: 本项目实现了一种基于 VAE-CycleGAN 的图像重建无监督缺陷检测算法。该算法结合了变分自编码器 (VAE) 和 CycleGAN 的优势，无需标注数据即可检测图像中的缺陷/异常。
> L16: - Segment Anything Model (SAM) for automatic image segmentation

## 星数曲线

```mermaid
xychart-beta
    title "DEVILENMO/Unsupervised-Defect-Detection-Project-Based-on-VAE-GAN-Architecture 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 89 --> 92
    line [90, 91, 91]
```

2026-11-24 90 → 2026-12-23 91（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ad77ae65e82b` · [字段定义](../../DATASET.md)*
