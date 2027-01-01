# google-deepmind/physics-IQ-benchmark

⭐ 407 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/google-deepmind/physics-IQ-benchmark) · [官网](https://physics-iq.github.io/) · 组织维护

**评测视频生成模型物理理解能力的基准数据集与榜单**

DeepMind 发布的 Physics-IQ 基准：以实拍的真实世界视频（3840×2160、30fps、多角度、双次录制覆盖自然物理变化）为素材，测试生成式视频模型对碰撞、流体、重力、磁性、光影等物理现象的理解。仓库提供 Physics-IQ Verified 改进版工作流、私有提交通道、公开榜单与提交规则（需实名、附技术报告、禁止用测试数据优化分数）。指标细节见 arXiv 报告。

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

- 实拍真实世界视频数据集，覆盖碰撞/流体/重力/磁性/光影等多类物理现象
- 每场景 3 个拍摄角度、双次录制以纳入自然物理变化
- 提供 Physics-IQ Verified 改进版（提示与指标质量改进）及提交工作流
- 公开 leaderboard 与提交规则，禁止匿名提交与用测试数据做分数优化

## 适用场景

- 在提交视频生成模型前用该基准测试其物理理解能力
- 查阅视频生成模型在物理理解维度的公开榜单成绩
- 按 Verified 工作流准备并私有上传生成视频参与评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Physics-IQ is a high-quality, realistic, and comprehensive benchmark dataset for evaluating physical understanding i
> L10: This repository contains the workflow for both Physics-IQ Verified (recommended benchmark variant) and the original

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/physics-IQ-benchmark 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 394 --> 408
    line [395, 397, 398, 400, 401, 402, 403, 404, 405, 407, 407]
```

2026-12-02 395 → 2027-01-01 407（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7bae8d6da44c` · [字段定义](../../DATASET.md)*
