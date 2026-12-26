# Kymora-org/Kymora

⭐ 10 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Kymora-org/Kymora) · [官网](https://landing-drab-six-14.vercel.app) · 个人维护

**面向数据科学者的 Rust 加速时序特征提取库**

以 Rust 为核心引擎、Python 为接口的时序特征提取库：通过 PyO3 直接借用 NumPy 缓冲、释放 GIL 并用 Rayon 并行计算，无需数据拷贝。提供 minimal/core33/extended/full 四档特征配置（10–543 个特征），支持批量提取、变长序列、滑动窗口与流式输入，可通过 sklearn Pipeline 集成，并为 TSFEL 提供兼容导入层。支持 1 至 4 个可选 extras（pandas/polars/sklearn），全部预编译 wheel 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 引擎：PyO3 零拷贝借用 + Rayon 并行 + 释放 GIL
- 四档特征配置：minimal(10)/core33(33)/extended(143)/full(543)
- 支持批量、变长序列、滑动窗口与流式提取
- 提供 `kymora.compat.tsfel` 兼容导入层与 sklearn Pipeline 集成

## 适用场景

- 为机器学习流程批量提取时序特征
- 将现有 TSFEL 代码迁移到本库
- 对长信号做滑动窗口特征流式提取
- 在 scikit-learn Pipeline 中作为变换器使用

## 场景标签

 · 领域:数据科学/机器学习特征工程

## 证据(README 行号)

> L3: **Fast time-series feature extraction for Python, powered by a native Rust engine.**
> L13: Kymora borrows contiguous NumPy buffers directly via PyO3, releases the GIL, and computes curated feature catalogs 

## 星数曲线

```mermaid
xychart-beta
    title "Kymora-org/Kymora 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d1026901117d` · [字段定义](../../DATASET.md)*
