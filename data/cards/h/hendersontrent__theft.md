# hendersontrent/theft

⭐ 47 · R · NOASSERTION · 推送 2026-11-03 · [GitHub](https://github.com/hendersontrent/theft) · [官网](https://hendersontrent.github.io/theft/) · 个人维护

**R 时间序列特征提取包：统一接口聚合约 6000 个特征**

面向 R 用户提供时间序列特征提取的统一接口：输入 tsibble 格式数据，调用 catch22、feasts、tsfeatures 等七组内置特征集（含四组 Python 库），输出 tidy 特征表；也支持传入自定义函数计算特征。R 特征集开箱即用，Python 特征集需 Python 3.10+ 并可由包自动创建虚拟环境。v0.6.1 起仅做特征提取，分析、可视化与分类比较功能移至配套包 theftdlc。已发布于 CRAN，有配套论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一接口接入约 6000 个来自 R 与 Python 库的时间序列特征
- 支持通过命名函数列表添加自定义特征
- 可为 Python 特征集自动创建虚拟环境并提供逐库安装函数
- 配套 theftdlc 包提供分析、可视化与特征集比较功能

## 适用场景

- 为时间序列分类任务批量提取特征并比较特征集表现
- 用 PCA 等方法对提取的特征空间进行投影可视化
- 在 tidyverts 工作流中处理 tsibble 时间序列数据

## 场景标签

 · 领域:数据科学/时间序列分析

## 证据(README 行号)

> L14: `theft` is an R package that gives a single, consistent interface for
> L15: extracting time-series features. It provides access to $\approx 6000$
> L104: `v0.6.1`, `theft` performs feature extraction only, and many functions

## 星数曲线

```mermaid
xychart-beta
    title "hendersontrent/theft 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 43 --> 48
    line [44, 45, 46, 47, 47]
```

2026-11-06 44 → 2026-12-06 47（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5ee478283a46` · [字段定义](../../DATASET.md)*
