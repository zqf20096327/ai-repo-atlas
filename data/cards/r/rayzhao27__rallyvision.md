# rayzhao27/rallyvision

⭐ 10 · Python · 推送 2026-11-23 · [GitHub](https://github.com/rayzhao27/rallyvision) · 个人维护

**对网球转播视频做球跟踪、场地检测与弹跳事件检测的科研项目**

RallyVision 由三个可独立训练与评估的子系统组成：基于 TrackNet 式热力图的球检测跟踪、检测 14 个场地关键点并估计单应变换的场地检测、以及结合外部预训练 E2E-Spot 视觉骨干与自训练 Temporal Transformer 的弹跳事件检测。集成管线用场地几何过滤球候选，将弹跳事件映射到俯视球场。项目同时记录诊断、对照实验与失败方案。权重未随仓库分发，需本地准备；明确声明结果不可用于判线。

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

- 三个独立子系统：球跟踪、场地检测与单应估计、弹跳事件检测
- 球模型在留出验证集上 0.960 F1，场地模型 0.982 关键点 F1，弹跳检测 0.759±0.028 F1
- 记录研究决策过程，包括失败的早期方案与 oracle 实验
- 本地运行于 Apple Silicon（PyTorch MPS），输出视频/弹跳地图/JSON/NPZ 四类文件

## 适用场景

- 分析网球转播视频中的击球弹跳时刻并映射到球场坐标
- 研究体育视频中的目标跟踪与时序事件检测方法
- 复现或扩展球跟踪、场地关键点检测等子系统的实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: RallyVision explores how to analyze tennis broadcast footage through three independent machine learning subsystems: 
> L73: RallyVision runs locally on Apple Silicon using PyTorch and MPS. The pipeline accepts a tennis video and combines t

## 星数曲线

```mermaid
xychart-beta
    title "rayzhao27/rallyvision 星数(近 3 点)"
    x-axis ["2026-10-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 11
    line [3, 10, 10]
```

2026-10-22 3 → 2027-01-01 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `49d9938dc28b` · [字段定义](../../DATASET.md)*
