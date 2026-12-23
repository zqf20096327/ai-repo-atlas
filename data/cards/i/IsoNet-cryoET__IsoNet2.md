# IsoNet-cryoET/IsoNet2

⭐ 42 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/IsoNet-cryoET/IsoNet2) · [官网](https://doi.org/10.64898/2025.12.09.693325) · 组织维护

**冷冻电子断层成像的深度学习校正工具，供结构生物学研究者使用**

面向冷冻电子断层成像（cryo-ET）的深度学习处理软件，用源自原始断层图像训练的神经网络同时执行缺失楔校正、去噪与 CTF 校正，输入为完整断层图或 even/odd 成对断层图。包含 prepare_star、deconv、make_mask、denoise、refine、predict 六个模块，通过 .star 文件记录数据路径与参数，提供 GUI（AppImage）与 CLI 两种使用方式。要求 Linux 64 位、NVIDIA GPU 与 CUDA 环境；低显存环境需调整 cube/batch 参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单网络同时完成缺失楔校正、去噪与 CTF 校正
- 支持 even/odd 成对断层图的 Noise2Noise 训练
- GUI 与 CLI 双入口，含作业队列与实时预览
- 提供教程数据集与视频教程

## 适用场景

- 校正 cryo-ET 重构断层图的缺失楔伪影
- 对成对断层图做 Noise2Noise 去噪训练
- 对已有断层图做 CTF 反卷积或网络校正

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: _IsoNet2_ is a deep-learning software package for simultaneous missing wedge correction, denoising, and CTF correcti
> L21: - Supported Hardware: NVIDIA GPUs (Ampere architecture or newer recommended).
> L27: - Operating System: Linux (64-bit).

## 星数曲线

```mermaid
xychart-beta
    title "IsoNet-cryoET/IsoNet2 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-17", "2026-12-18", "2026-12-23"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-24 40 → 2026-12-23 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bb6c14bbc77e` · [字段定义](../../DATASET.md)*
