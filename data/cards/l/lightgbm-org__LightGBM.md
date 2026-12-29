# lightgbm-org/LightGBM

⭐ 19,130 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lightgbm-org/LightGBM) · [官网](https://lightgbm.readthedocs.io/en/latest/) · 组织维护

**梯度提升框架：为排序、分类等机器学习任务提供训练与预测**

基于决策树算法的梯度提升（GBT/GBDT/GBRT/GBM/MART）框架，支持并行、分布式与 GPU 训练，可处理大规模数据，用于排序、分类等机器学习任务。提供 Python、R、C++ 等多语言包，经 PyPI、conda、CRAN、NuGet、Winget 等渠道分发。文档站点由本仓库生成；提供 FLAML 与 Optuna 自动调参的集成示例；维护者列出大量非官方外部仓库覆盖模型转换、推理加速、Spark/Kubernetes 集成等场景。项目 2026 年 3 月从 Microsoft/LightGBM 迁移至 lightgbm-org/LightGBM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 1,345 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)

## 能力要点

- 支持并行、分布式与 GPU 学习（L28）
- 提供 Python/R/C# 等多语言发行包（PyPI/conda/CRAN/NuGet/Winget）
- 文档站点由仓库生成并含示例与参数清单
- 列出 PMML/ONNX 转换、GPU 推理等外部生态项目

## 适用场景

- 对表格数据训练分类或排序模型
- 多机分布式训练大规模数据集
- 通过 FLAML/Optuna 做超参数自动调优
- 将模型转换为 PMML/ONNX 或编译部署到其他语言

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L23: LightGBM is a gradient boosting framework that uses tree based learning algorithms. It is designed to be distribute
> L28: - Support of parallel, distributed, and GPU learning.

## 星数曲线

```mermaid
xychart-beta
    title "lightgbm-org/LightGBM 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 19015 --> 19140
    line [19025, 19034, 19044, 19048, 19049, 19048, 19052, 19060, 19065, 19067, 19072, 19074, 19075, 19085, 19088, 19090, 19097, 19098, 19097, 19109, 19112, 19117, 19122, 19124, 19129, 19130, 19130]
```

2026-11-30 19,025 → 2026-12-29 19,130（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `dc3b89b16111` · [字段定义](../../DATASET.md)*
