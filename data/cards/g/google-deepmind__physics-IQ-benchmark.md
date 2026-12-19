# google-deepmind/physics-IQ-benchmark

⭐ 403 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/google-deepmind/physics-IQ-benchmark) · [官网](https://physics-iq.github.io/) · 组织维护

**评测生成式视频模型物理理解能力的基准数据集**

Physics-IQ 是评估生成式视频模型物理理解能力的高质量实拍基准数据集，附有改进版 Physics-IQ Verified（提示词与指标质量改进）。仓库提供两个版本的评测工作流，场景覆盖碰撞、流体、重力、材料属性、光影、磁学等物理现象，每场景 3 个拍摄角度、重复录制两次以捕捉自然物理变化，视频为 3840×2160@30fps 实拍非渲染。README 维护两个公开排行榜（Verified 与 Original），并提供提交规则：需署名、附可复现文档、禁止用测试数据优化分数、前三名需报告四次独立运行的均值与标准差。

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

- 实拍视频基准（3840×2160、30fps、非渲染）
- 场景覆盖碰撞、流体、重力、光影、磁学等多类物理现象，每场景 3 个角度、两次录制
- 维护 Physics-IQ Verified 与 Original 两个公开排行榜，接受 PR 申报成绩
- 提交规则要求可复现文档并禁止用测试数据优化分数

## 适用场景

- 在提交自己的视频生成模型前用该基准评测物理理解能力
- 查看各视频生成模型在物理真实性上的公开成绩
- 按提交规则向 Verified 排行榜申报分数并附方法文档

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Physics-IQ is a high-quality, realistic, and comprehensive benchmark dataset for evaluating physical understanding i
> L10: This repository contains the workflow for both Physics-IQ Verified (recommended benchmark variant) and the original
> L103: 1. **Identify the submitter.** We do not accept anonymous submissions.

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/physics-IQ-benchmark 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-19"]
    y-axis "stars" 392 --> 404
    line [393, 394, 395, 397, 398, 400, 401, 402, 403]
```

2026-11-20 393 → 2026-12-19 403（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `508d0464ffdc` · [字段定义](../../DATASET.md)*
