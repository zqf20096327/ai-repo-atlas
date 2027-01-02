# YeyingLab/night-enhancement

⭐ 467 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/YeyingLab/night-enhancement) · [官网](https://arxiv.org/abs/2207.10564) · 个人维护 · 中文 README

**夜间图像增强模型实现：低光增强与光效抑制（ECCV 2022）**

ECCV 2022 论文《Unsupervised Night Image Enhancement: When Layer Decomposition Meets Light-Effects Suppression》的官方实现。提供两个功能：无监督低光增强（LOL 数据集预训练模型，main.py 测试与训练）和光效抑制（去光斑/眩光/光晕模型，main_delighteffects.py 测试，三种分解演示脚本）。README 提供数据集（light-effects、LED、GTA5 夜雾、合成光效）、预训练模型下载（Dropbox/百度网盘）、MATLAB 辅助脚本与 PSNR/SSIM 指标表，并提供 Replicate 在线测试入口。面向计算机视觉研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无监督低光增强：LOL 预训练模型 + 测试/训练脚本（main.py）
- 光效抑制：去光效模型 + 层分解演示（demo.py/demo_separation.py/MATLAB）
- 附带 4 个夜间数据集与预训练模型下载（Dropbox/百度网盘）
- Replicate 在线测试入口

## 适用场景

- 复现论文的低光增强与光效抑制实验
- 对夜间照片运行去光效或增强的推理测试
- 下载 light-effects 等数据集用于相关研究

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L4: This is an implementation of the following paper.
> L57: # 1. Low-Light Enhancement:
> L113: # 2. Light-Effects Suppression:

## 星数曲线

```mermaid
xychart-beta
    title "YeyingLab/night-enhancement 星数(近 3 点)"
    x-axis ["2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 466 --> 469
    line [468, 467, 467]
```

2026-12-23 468 → 2027-01-02 467（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d08bb23fe6bd` · [字段定义](../../DATASET.md)*
