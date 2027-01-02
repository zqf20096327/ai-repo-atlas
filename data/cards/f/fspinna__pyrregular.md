# fspinna/pyrregular

⭐ 26 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/fspinna/pyrregular) · [官网](https://fspinna.github.io/pyrregular/) · 组织维护

**不规则时间序列的数据集、分类器与基准库**

面向不规则采样时间序列的 Python 框架，发布于 ICLR 2026。提供 34 个天然不规则数据集的按需下载与统一稀疏 xarray 表示，可转换为 sktime、aeon、tslearn、PyPOTS 等库的稠密格式；内置 20 个即用的分类/回归管线（含论文评估的 12 个分类器），并提供 `pyrregular.paper` 模块按论文原始配置复现基准结果。数据托管在 Hugging Face 并按版本标签管理，回归任务仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 个不规则时间序列数据集，统一格式、按需下载、版本化管理
- 保留不规则性的稀疏 xarray 表示，支持向 sktime/aeon/tslearn/PyPOTS 转换
- 20 个分类/回归管线，含论文的 12 个分类器
- pyrregular.paper 模块按 data-v1 与原始切分复现论文基准

## 适用场景

- 为不规则采样/含缺失值的时间序列找到合适的分类管线
- 加载 34 个公开数据集开展时间序列分类研究
- 复现 ICLR 2026 论文的基准表格
- 将不规则数据转换为 sktime/aeon 等库可用的格式

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L7: Pyrregular is a Python framework for irregular time series: irregularly sampled
> L16: - **models and benchmarks**: ready-to-use classification and regression pipelines,
> L155: The paper evaluates 12 classifiers on 34 datasets. `pyrregular.paper` gives that benchmark as it was run,

## 星数曲线

```mermaid
xychart-beta
    title "fspinna/pyrregular 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-03 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d8873934d798` · [字段定义](../../DATASET.md)*
