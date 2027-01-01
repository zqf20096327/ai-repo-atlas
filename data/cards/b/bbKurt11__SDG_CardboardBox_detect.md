# bbKurt11/SDG_CardboardBox_detect

⭐ 14 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/bbKurt11/SDG_CardboardBox_detect) · [官网](https://www.youtube.com/watch?v=2sVSZpJezgQ) · 个人维护

**用 Blender 合成数据训练 YOLOv8 检测纸箱缺陷的 Sim-to-Real 项目**

以纸箱缺陷检测为载体的合成数据生成（SDG）研究展示：在 Blender 场景中做域随机化渲染，经掩码通道自动生成 YOLO 标注，产出 6,000+ 张合成图，与 44 张真实图混合训练两阶段 YOLO 模型（YOLO1 定位纸箱、YOLO2 识别污渍/破洞），支持摄像头实时与视频文件推理。README 记录了六组消融实验与四项工程发现，包括真实干净负样本锚定、best.pt 早期锁定等问题；Blender 场景文件未纳入版本控制，完整复现需自备场景，推理脚本与预训练权重可独立运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Blender 域随机化渲染 + 掩码通道自动生成 YOLO 标注
- 4,000 合成图 + 44 真实图混合训练的两阶段 YOLO 推理管线
- 六组消融对比（real-only / 纯合成 / hybrid / 顺序微调）
- 预训练权重支持实时摄像头与视频推理，无需 Blender

## 适用场景

- 小样本工业缺陷检测中用合成数据扩充训练集
- 学习 Blender 合成数据到真实图像的迁移训练流程
- 复现合成+真实混合训练的消融实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **From 44 real labels to 13/14 defects caught with 0/26 false alarms** — Blender SDG + Two-Stage YOLO + Sim-to-Rea
> L156: > **Note — This repository is a research showcase for Synthetic Data Generation (SDG).**
> L166: - NVIDIA RTX 4050 Laptop (6 GB VRAM) / CUDA 12.1

## 星数曲线

```mermaid
xychart-beta
    title "bbKurt11/SDG_CardboardBox_detect 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b5d612948c5b` · [字段定义](../../DATASET.md)*
