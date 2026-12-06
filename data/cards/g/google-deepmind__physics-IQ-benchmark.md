# google-deepmind/physics-IQ-benchmark

⭐ 400 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/google-deepmind/physics-IQ-benchmark) · [官网](https://physics-iq.github.io/) · 组织维护

**评测生成式视频模型物理理解能力的基准数据集与流程**

由 Google DeepMind 发布的基准数据集：用真实摄影机拍摄的现实视频评测视频生成模型对碰撞、流体、重力、光影、磁性等物理现象的理解。包含原始 Physics-IQ 与改进提示词与评分指标的 Physics-IQ Verified 两个变体；每个场景从 3 个角度拍摄 3840×2160@30fps，并重复录制两次以覆盖自然物理变化。仓库提供评分工作流脚本（physiq/run_physics_iq.py）与公开排行榜，测试数据经 Hugging Face 自动审批后下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实拍摄（非渲染）的基准视频，覆盖多种物理现象与 3 视角
- 提供 Physics-IQ Verified 与 Original 两个评测工作流
- 公开排行榜收录 i2v 与 multiframe (v2v) 两类输入的模型得分
- 测试数据经 Hugging Face 数据集发布，访问请求自动审批

## 适用场景

- 评测自研视频生成模型的物理合理性得分
- 对比不同视频生成模型在物理理解任务上的表现
- 了解视频生成领域物理理解的评测方法与指标设计

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: # Physics-IQ and Physics-IQ Verified: Benchmarking physical understanding in generative video models
> L7: Physics-IQ is a high-quality, realistic, and comprehensive benchmark dataset for evaluating physical understanding i
> L10: This repository contains the workflow for both Physics-IQ Verified (recommended benchmark variant) and the original

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/physics-IQ-benchmark 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 380 --> 401
    line [381, 388, 389, 390, 391, 392, 393, 394, 395, 397, 398, 400, 400]
```

2026-11-06 381 → 2026-12-06 400（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `bb6bbe9302c3` · [字段定义](../../DATASET.md)*
