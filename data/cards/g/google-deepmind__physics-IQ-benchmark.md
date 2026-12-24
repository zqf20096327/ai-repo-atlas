# google-deepmind/physics-IQ-benchmark

⭐ 404 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/google-deepmind/physics-IQ-benchmark) · [官网](https://physics-iq.github.io/) · 组织维护

**评测视频生成模型物理理解能力的基准数据集**

DeepMind 发布的物理理解基准：用实拍（非渲染）的 4K/30fps 真实视频构建数据集，覆盖碰撞、流体、重力、磁性、光影等物理现象，每个场景 3 个拍摄角度、录制两次以捕捉自然物理变化。评测流程为让被测视频生成模型续写视频后按指标打分，满分为 100%。仓库提供 Physics-IQ 原版与改进提示词和指标的 Physics-IQ Verified 两个变体的评测工作流，维护公开排行榜并规定了匿名提交禁止、禁止测试集调优、需报告多次独立运行等提交规则。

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

- 实拍 3840×2160@30fps 真实视频数据集，非渲染
- 覆盖碰撞、流体、重力、材料属性、光影、磁性等多类物理现象
- 每个场景 3 个拍摄角度、两次录制以捕捉自然变化
- Verified 变体要求实名提交、禁止用测试数据优化分数

## 适用场景

- 评测我的视频生成模型对物理规律的理解程度
- 查询各视频生成模型在该基准上的公开得分
- 按 Verified 规则提交模型的评测结果上榜

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Physics-IQ is a high-quality, realistic, and comprehensive benchmark dataset for evaluating physical understanding i
> L10: This repository contains the workflow for both Physics-IQ Verified (recommended benchmark variant) and the original

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/physics-IQ-benchmark 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-24"]
    y-axis "stars" 393 --> 405
    line [394, 395, 397, 398, 400, 401, 402, 403, 404]
```

2026-11-25 394 → 2026-12-24 404（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3198bb6e3284` · [字段定义](../../DATASET.md)*
