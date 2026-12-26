# nla-group/fABBA

⭐ 56 · Python · BSD-3-Clause · 推送 2026-12-19 · [GitHub](https://github.com/nla-group/fABBA) · 组织维护

**时间序列符号化近似 Python 库：将信号转为字符串**

fABBA 将时间序列拟合为折线段，把长度和增量相近的段分组映射为字符并生成 codebook，实现有损的符号近似。可用字符串搜索重复模式、以符号计数构建特征、或用 codebook 近似重构信号。提供 fABBA/ABBA/ABBAbase/JABBA/QABBA/XABBA 多种估计器，支持共享 codebook 跨序列编码、量化位宽控制与 JSON 导出，附 Beef 数据集与示例脚本。近似为有损过程，需保存 codebook 与起始值方可解码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种估计器：学习字母表、指定聚类数、自定义聚类算法、共享 codebook 跨序列 transform
- 支持量化位宽（bits_for_len/bits_for_inc）控制 codebook 精度
- 内置 Beef 数据集（30 训练/30 测试序列）与多通道数据、特征提取指南
- 提供 4 个示例脚本演示噪声、容差扫描、codebook 导出与分类用法

## 适用场景

- 对时间序列降维并构建符号特征用于分类或聚类
- 在字符串中搜索信号的重复模式
- 对多条时间序列用共享 codebook 做统一编码
- 研究量化位宽对 codebook 精度的影响

## 场景标签

 · 领域:机器学习/时间序列分析

## 证据(README 行号)

> L5: **fABBA is a Python library that converts time series into strings of symbols.** It fits straight lines to a signal 
> L93: 1. **fABBA software** — Chen, X. & Güttel, S. (2024). fABBA: A Python library for the fast symbolic approximation o

## 星数曲线

```mermaid
xychart-beta
    title "nla-group/fABBA 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-26"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-27 55 → 2026-12-26 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2e4d689e404e` · [字段定义](../../DATASET.md)*
