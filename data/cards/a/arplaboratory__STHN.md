# arplaboratory/STHN

⭐ 88 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/arplaboratory/STHN) · [官网](https://xjh19971.github.io/STHN/) · 组织维护

**无人机热红外与卫星影像单应性估计的研究实现库**

RA-L 2024 论文 STHN 的官方代码库，提供深度单应性估计模型的推理、训练与评估流程，用于无人机热红外图像与卫星影像的地理定位对齐。支持单阶段与两阶段两种模型，演示脚本自动从 Hugging Face 下载模型；附带基于 Boson-nighttime 扩展的 122 GB 数据集（含 TGM 生成的热成像数据），训练脚本面向 slurm 系统（sbatch）。conda 环境通过 env.yml 创建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供单阶段与两阶段模型的推理 demo，自动从 Hugging Face 下载模型
- 扩展 STGL Boson-nighttime 数据集并附带 TGM 生成的热成像数据（122 GB）
- 支持 W_S=512 与 W_S=1536 两种分辨率的粗对齐与精化训练
- 基于 kornia 实现的 DLT 求解 3x3 单应性矩阵

## 适用场景

- 无人机热红外影像与卫星图像的地理定位对齐研究
- 复现或对比热成像单应性估计方法
- 基于该数据集训练评估图像匹配基线模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: This is the official repository for STHN: Deep Homography Estimation for UAV Thermal Geo-localization with Satellite
> L29: To quickly get started with STHN, we provide a `STHN_demo.py` script. This demo automatically downloads the model f

## 星数曲线

```mermaid
xychart-beta
    title "arplaboratory/STHN 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-11-06 88 → 2026-12-06 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `542a7927facd` · [字段定义](../../DATASET.md)*
