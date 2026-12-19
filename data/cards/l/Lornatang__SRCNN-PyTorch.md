# Lornatang/SRCNN-PyTorch

⭐ 152 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Lornatang/SRCNN-PyTorch) · 个人维护 · 中文 README

**SRCNN 超分辨率算法的 PyTorch 复现：训练/推理图像超分**

对论文 Image Super-Resolution Using Deep Convolutional Networks 的逐层 PyTorch 复现。用户提供预训练权重（Google Drive/Baidu Drive 下载），覆盖 DIV2K、Set5、Set14 等多个数据集，通过修改 config.py 即可完成测试、训练与断点续训，并附推理脚本将低分辨率图像生成高分辨率图像。README 列出项目在 Set5/Set14/BSD200 上的 PSNR/SSIM 复现结果并与论文原值对照。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SRCNN 算法的逐层 PyTorch 复现
- 修改 config.py 即可切换测试/训练/续训模式
- 提供 x2/x3/x4 倍率的预训练权重与多个数据集下载
- 附 inference.py 推理脚本，输入低清图像输出超分图像

## 适用场景

- 对单张低分辨率图像做超分辨率重建
- 复现论文 PSNR/SSIM 结果进行实验对比
- 基于该框架训练自定义倍率的 SRCNN 模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: This repository contains an op-for-op PyTorch reimplementation of Image Super-Resolution Using Deep Convolutional Ne
> L61: python ./inference.py --inputs_path ./figure/butterfly_lr.png --output_path ./figure/butterfly_sr.png --weights_pat
> L83: We propose a deep learning method for single image super-resolution (SR). Our method directly learns an end-to-end 

## 星数曲线

```mermaid
xychart-beta
    title "Lornatang/SRCNN-PyTorch 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 151 --> 153
    line [152, 152]
```

2026-12-18 152 → 2026-12-19 152（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e64de4c0724c` · [字段定义](../../DATASET.md)*
