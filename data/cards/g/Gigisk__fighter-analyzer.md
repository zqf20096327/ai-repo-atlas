# Gigisk/fighter-analyzer

⭐ 3 · 推送 2026-12-05 · [GitHub](https://github.com/Gigisk/fighter-analyzer) · 个人维护

**面向 UFC 单机位转播的视觉分析：识别、3D 重建与统计**

从单机位 UFC 转播视频出发的 12 阶段视觉流水线：识别每帧中两名选手与裁判身份，输出 2D 骨架与贴合的 3D 身体，估计相机与笼位并给出选手在垫面上的位置及不确定性，识别打击、抱摔等事件并产出与 UFCStats 官方数据对照的每回合统计。使用六个微调模型，经 MuJoCo 接触求解保持身体物理合理，模型经 ONNX Runtime 与 TensorRT FP16 在 GPU 上运行，不静默回退 CPU。源码私有，README 仅展示结果。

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

- 单机位输入产出身份识别、2D/3D 身体、相机与笼位估计及每回合统计
- 六个微调模型：RF-DETR 检测器、垫面分割、笼关键点网络、PMPose、SAM 3D Body 解码器
- MuJoCo 接触求解与基于 DINOv3 特征的小型分类器处理缠抱中的身份区分
- 附 80+ 打击动作的 3D 动作库、训练应用与 UE5 原型（开发中）

## 适用场景

- 从单机位格斗转播视频生成选手追踪与 3D 重建
- 对照 UFCStats 官方数据核对每回合打击与控制时间统计
- 格斗训练场景中检索 3D 打击动作库并生成训练计划

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Computer vision for UFC broadcasts.** One camera goes in. Tracked fighters, 3D bodies and fight statistics come ou
> L25: One command takes a single-camera UFC broadcast and produces:
> L63: - **Speed:** the models run through ONNX Runtime and TensorRT (FP16) on the GPU. The pipeline refuses to fall back

## 星数曲线

```mermaid
xychart-beta
    title "Gigisk/fighter-analyzer 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3810b373481d` · [字段定义](../../DATASET.md)*
