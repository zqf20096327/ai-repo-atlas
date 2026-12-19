# hendersontrent/Rcatch22

⭐ 25 · C · 推送 2026-12-17 · [GitHub](https://github.com/hendersontrent/Rcatch22) · 个人维护

**计算时间序列 22 个规范特征（catch22）的 R 包**

Rcatch22 提供 catch22 中 22 个规范时间序列特征的计算，特征用 C 编码实现，计算量随时间序列长度近线性扩展。可通过 catch24 参数额外加入均值与标准差两个特征；支持输出短名称、按名称计算单个特征，并对无法估计的特征做 NaN 掩蔽处理。自 1.0.0 起每个特征精确复现 hctsa v3.0.0 的对应值。面向需要在时间序列上提取特征的用户，稳定版发布于 CRAN，开发版从 GitHub 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 catch22 时间序列特征的 C 编码高效实现
- catch24 选项额外加入均值与标准差
- 支持按名称/短名称计算单个特征，输出特征名称对照表
- 自 1.0.0 起精确复现 hctsa v3.0.0 的特征值

## 适用场景

- 为时间序列机器学习模型批量提取特征
- 需要复现 hctsa/catch22 特征值的研究工作
- 通过 theft 包在 R 与 Python 中统一访问多个特征集

## 场景标签

 · 领域:数据科学/时间序列特征提取

## 证据(README 行号)

> L8: R package for the calculation of [22 CAnonical Time-series
> L9: CHaracteristics](https://github.com/DynamicsAndNeuralSystems/catch22).
> L10: The package is an efficient implementation that calculates time-series

## 星数曲线

```mermaid
xychart-beta
    title "hendersontrent/Rcatch22 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-19"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-20 24 → 2026-12-19 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4696e8e379c8` · [字段定义](../../DATASET.md)*
