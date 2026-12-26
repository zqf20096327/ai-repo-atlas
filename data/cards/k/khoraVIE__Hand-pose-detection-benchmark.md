# khoraVIE/Hand-pose-detection-benchmark

⭐ 8 · Jupyter Notebook · MIT · 推送 2026-12-25 · [GitHub](https://github.com/khoraVIE/Hand-pose-detection-benchmark) · 组织维护

**第一人称视频 3D 手部与相机跟踪的统一基准测试**

对六个已发表方法（MINT、HaWoR、Dyn-HaMR 及三个 ACE-Ego-Hand 变体）在相同的 400 段第一人称视频（EgoDex 与 EgoVerse Aria，共 9 小时）上以同一指标评分，输出手部形状、朝向、相机旋转、漂移、覆盖与 GPU 成本的排行榜。每个方法或数据集封装为一个 Python 文件并统一输出位姿格式，用户可编写一个类接入新方法使其出现在排行榜。核心环境用 pip 安装，各方法在各自独立环境中运行，评测结果用 pytest 集成测试复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个方法 × 400 段片段的统一排行榜与指标定义
- 以设备跟踪（Vision Pro ARKit / Aria MPS）为真值评分
- 统一位姿格式（相机 4x4 矩阵 + 每手 21 关节）与单文件接入接口
- 三个可在 CPU 上运行的教程 notebook

## 适用场景

- 复现并核对手部姿态估计方法的排行榜数字
- 按统一指标对比接入自己的手部跟踪方法
- 研究第一人称视频下手部与相机跟踪的失败案例

## 场景标签

`模型评测` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L4:  Six published methods, run on the same 400 egocentric clips and scored the same way.
> L22: - **Scores hands and camera**: hand shape, hand orientation, camera rotation, drift, coverage and GPU cost.
> L100: Each dataset has a fixed set of 200 episodes, listed in

## 星数曲线

```mermaid
xychart-beta
    title "khoraVIE/Hand-pose-detection-benchmark 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-25 8 → 2026-12-26 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6701a615306d` · [字段定义](../../DATASET.md)*
