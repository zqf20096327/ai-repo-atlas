# imharrisonking/canopy

⭐ 14 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/imharrisonking/canopy) · 个人维护

**卫星影像屋顶分割的训练与评估工具包**

面向 SpaceNet 2 卫星影像的数据准备与分割模型训练工具包：将 RGB GeoTIFF 与建筑物 GeoJSON 标签配对、重投影并栅格化为掩膜，按空间块分层划分 train/val/test，生成含 SHA-256 清单的可复现快照。提供 U-Net 基线及六种架构（ConvNeXt-Tiny、Swin-V2 等）的受控对比，支持 CPU 冒烟检查与 Modal 云端执行，输出 IoU/precision/recall/Dice 指标、阈值扫描与预测画廊。本地大规模运行设有 RAM/磁盘/CPU 预检门槛。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- prepare-spacenet2 生成含 SHA-256 清单与空间分块划分的可复现快照
- canopy CLI 支持 train/evaluate/compare，输出 IoU、Dice 与阈值扫描
- canopy-workflow 提供本地 CPU/GPU 与 Modal 云端两种执行后端
- 内置四张巴黎真实影像冒烟夹具，CI 可离线运行且无需 GPU

## 适用场景

- 在 SpaceNet 2 数据上训练建筑物/屋顶分割模型
- 对比多种分割架构在同一测试切分上的 IoU 表现
- 在低配机器上用内置夹具做 CPU 冒烟验证
- 通过 Modal 云端跑完 prepare→train→validation 全流程

## 场景标签

`目标检测` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L3: Canopy prepares SpaceNet 2 satellite imagery and building labels, trains segmentation models, and is developing area
> L84: The checked-in `configs/experiments/spacenet2-unet-baseline.toml` defines the four-level binary U-Net baseline (see

## 星数曲线

```mermaid
xychart-beta
    title "imharrisonking/canopy 星数(近 2 点)"
    x-axis ["2026-12-10", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-10 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef4691df10ec` · [字段定义](../../DATASET.md)*
