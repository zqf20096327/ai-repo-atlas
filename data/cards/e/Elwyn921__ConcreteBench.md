# Elwyn921/ConcreteBench

⭐ 89 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Elwyn921/ConcreteBench) · [官网](https://concretedataset.org/) · 个人维护 · 中文 README

**面向机器学习的开源混凝土强度数据集与 Python 加载器**

混凝土抗压强度与配合比开源数据集：汇集 81 个公开数据源的 87,918 条记录，去重为 69,255 条独立测试，每条记录溯源到来源仓库与原始文件（工作表与行号），跨源重复项被链接而非删除。以 Python 包发布，提供 load_tests() 加载接口、按来源分组的防泄漏训练/测试切分键、逐行质量标记与许可分层标注；官方切分与基线模型计划在后续版本提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 87,918 条记录去重为 69,255 条独立测试，每行溯源到公开来源
- 提供防泄漏分组键，保持同一来源的测试在同一侧切分
- 逐行质量标记、许可分层（CC BY/MIT、CC BY-NC、仅溯源）与去重审计
- pip 安装的 Python 加载器，数据 SHA-256 校验并本地缓存

## 适用场景

- 为混凝土强度预测模型准备训练与测试数据
- 按材料族（UHPC、地聚物、再生骨料等）筛选数据做基准评测
- 需要数据溯源与许可合规的土木工程研究

## 场景标签

 · 领域:土木工程/材料数据集

## 证据(README 行号)

> L15: ConcreteBench is the largest and most complete open concrete compressive strength dataset, built for machine learni
> L24: **Evaluate models.** `load_tests()` gives the independent tests directly, one row each with flagged rows dropped, p
> L55: - **Provenance on every row**: its deposit and original file, the sheet and row where they are recorded, and the MD

## 星数曲线

```mermaid
xychart-beta
    title "Elwyn921/ConcreteBench 星数(近 21 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 97
    line [3, 5, 7, 10, 17, 18, 20, 23, 27, 29, 33, 34, 40, 45, 52, 58, 63, 78, 85, 89, 89]
```

2026-12-12 3 → 2027-01-02 89（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bce047b16419` · [字段定义](../../DATASET.md)*
