# hendersontrent/theft

⭐ 47 · R · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/hendersontrent/theft) · [官网](https://hendersontrent.github.io/theft/) · 个人维护

**时间序列特征提取的 R 统一接口库，聚合约 6000 个特征**

R 包，为时间序列特征提取提供单一一致接口：从 6 个既有 R/Python 特征包（catch22、feasts、tsfeatures、Kats、tsfresh、TSFEL、pyhctsa）聚合约 6000 个特征，支持自定义特征函数。输入 tsibble 时序数据框，输出可直接分析的特征值表；Python 特征集需 Python≥3.10 环境，包可代建虚拟环境。配套包 theftdlc 提供特征分析、可视化、分类比较与降维功能，自 v0.6.1 起 theft 仅负责特征提取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 6 个来源包约 6000 个特征，单一 feature_set 参数调用
- 支持传入自定义特征函数列表计算自有特征
- 提供 4 组基线特征集（fft/quantiles/moments 等）用于对比
- install_python_pkgs() 可代建虚拟环境并安装 Python 依赖

## 适用场景

- 对时序数据批量提取多来源特征做机器学习分析
- 对比不同特征集在分类任务上的表现
- 自定义特征函数并与既有特征集统一计算

## 场景标签

 · 领域:时间序列分析/机器学习

## 证据(README 行号)

> L12: `theft` is an R package that gives a single, consistent interface for
> L13: extracting time-series features. It provides access to $\approx 6000$

## 星数曲线

```mermaid
xychart-beta
    title "hendersontrent/theft 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-05", "2026-12-25"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-11-26 45 → 2026-12-25 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2aaf8f457d92` · [字段定义](../../DATASET.md)*
