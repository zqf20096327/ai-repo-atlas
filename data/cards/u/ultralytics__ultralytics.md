# ultralytics/ultralytics

⭐ 64,475 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ultralytics/ultralytics) · [官网](https://platform.ultralytics.com) · 组织维护 · 中文 README

**给开发者提供目标检测等视觉任务的 YOLO 模型训练与推理库**

Ultralytics 维护的 YOLO 系列模型 Python 库，覆盖目标检测、实例分割、语义分割、深度估计、图像分类、姿态估计、目标跟踪与旋转框检测等任务，提供 n/s/m/l/x 五档预训练权重（首次使用时自动下载）。通过 `yolo` CLI 或 Python API 进行训练、验证、预测与部署；要求 Python>=3.8 与 PyTorch>=1.8；商业使用需申请 Enterprise License。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,467 位贡献者
- 涨星:近 1 天 **+32**(自 20261016 起算)
- 安装:pypi 包 `ultralytics` 月下载 4,182,818

## 能力要点

- CLI（yolo 命令）与 Python API 两种使用方式，支持 train/val/predict/deploy
- 检测、分割、语义分割、深度估计、分类、姿态、跟踪、OBB 多任务模型
- n/s/m/l/x 五档规模预训练权重，首次使用自动下载
- 提供 PyPI、Conda、Docker、Git 源码多种安装途径

## 适用场景

- 在图像/视频上运行目标检测、实例分割或姿态估计推理
- 在 COCO 等数据集上训练自定义检测模型
- 通过 CLI 快速验证模型精度与延迟指标

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L19: Ultralytics creates cutting-edge, state-of-the-art (SOTA) YOLO models built on years of foundational research in co
> L49: Install the `ultralytics` package, including all requirements, in a **Python>=3.8** environment with **PyTorch>=1.8
> L65: You can use Ultralytics YOLO directly from the Command Line Interface (CLI) with the `yolo` command:

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/ultralytics 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 63589 --> 64555
    line [63669, 63687, 63749, 63782, 63815, 63821, 63847, 63889, 63924, 63976, 64005, 64026, 64039, 64075, 64148, 64181, 64203, 64217, 64233, 64274, 64284, 64338, 64358, 64380, 64396, 64432, 64475]
```

2026-11-24 63,669 → 2026-12-23 64,475（+806）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4ddc5161757b` · [字段定义](../../DATASET.md)*
