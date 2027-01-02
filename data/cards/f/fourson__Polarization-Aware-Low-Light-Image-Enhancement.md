# fourson/Polarization-Aware-Low-Light-Image-Enhancement

⭐ 36 · Python · 推送 2026-12-31 · [GitHub](https://github.com/fourson/Polarization-Aware-Low-Light-Image-Enhancement) · 组织维护

**偏振感知低光图像增强的论文官方实现（AAAI 2023）**

AAAI 2023 Oral 论文的官方代码：提出 Stokes 域增强管线与双分支神经网络，对低光下退化的偏振图像（DoP/AoP）做偏振感知增强，并展示在反射去除与偏振形状恢复两个场景中的应用。仓库提供 RGB 与灰度两类预训练模型、推理/训练脚本、AoP/DoP/S0/S1/S2 可视化脚本、PSNR/SSIM 指标计算流程，以及首个偏振低光增强开源数据集 PLIE 的预处理脚本（基于 Lucid Vision Phoenix 偏振相机采集）。面向偏振成像与低光增强方向的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stokes 域增强管线 + 双分支神经网络的官方实现
- 提供 RGB 与灰度（含真实偏振相机）预训练模型与推理命令
- 附带 PLIE 数据集：成对偏振低光/正常光图像及预处理脚本
- 提供 DoP/AoP/S0/S1/S2 可视化脚本与统一 PSNR/SSIM 计算口径

## 适用场景

- 对偏振相机的低光灰度图像做偏振增强后再跑反射去除等下游任务
- 复现论文结果或在 PLIE 数据集上训练自己的模型
- 可视化和分析偏振图像的 DoP/AoP/Stokes 分量

## 场景标签

`图像视频处理` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L9: Polarization-based vision algorithms have found uses in various applications since polarization provides additional 
> L30: ## Pre-trained models
> L33: ## Inference

## 星数曲线

```mermaid
xychart-beta
    title "fourson/Polarization-Aware-Low-Light-Image-Enhancement 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2027-01-01 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d30df1a954d1` · [字段定义](../../DATASET.md)*
