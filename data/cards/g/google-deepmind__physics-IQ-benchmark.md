# google-deepmind/physics-IQ-benchmark

⭐ 402 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/google-deepmind/physics-IQ-benchmark) · [官网](https://physics-iq.github.io/) · 组织维护

**评测生成视频模型物理理解能力的基准数据集与工作流**

Physics-IQ 是评估生成式视频模型物理理解能力的数据集，包含真实拍摄（非渲染）的视频场景，覆盖碰撞、流体、重力、材料属性、光影、磁性等物理现象，每场景 3 个视角、4K 30fps 分辨率。仓库提供两个评测变体的工作流：Physics-IQ Verified（推荐，改进了 prompt 与指标）和 Original，通过 physiq/run_physics_iq.py 运行评测，维护公开 leaderboard，支持通过 Hugging Face 私有提交生成视频获取评分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实拍摄视频数据集，覆盖碰撞、流体、重力、磁性等多种物理现象
- 提供 Physics-IQ Verified 与 Original 两套评测工作流
- 公开 leaderboard 收录 v2v 与 i2v 两类输入的模型得分
- 数据集从 Hugging Face 下载，支持私有提交评分

## 适用场景

- 评测视频生成模型生成内容的物理合理性
- 为新训练的视频模型获取 leaderboard 排名
- 研究视频模型对不同物理现象的建模能力

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Physics-IQ is a high-quality, realistic, and comprehensive benchmark dataset for evaluating physical understanding i
> L10: This repository contains the workflow for both Physics-IQ Verified (recommended benchmark variant) and the original
> L150: - **Physics-IQ Verified Workflow**: recommended benchmark with improved prompts, masks, and scoring. This is the d

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/physics-IQ-benchmark 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-17"]
    y-axis "stars" 391 --> 403
    line [392, 393, 394, 395, 397, 398, 400, 401, 402, 402]
```

2026-11-18 392 → 2026-12-17 402（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c208f3c9c50b` · [字段定义](../../DATASET.md)*
