# nla-group/fABBA

⭐ 56 · Python · BSD-3-Clause · 推送 2026-12-16 · [GitHub](https://github.com/nla-group/fABBA) · 组织维护

**时间序列符号化近似 Python 库，用于降维与压缩**

fABBA 是实现 ABBA 系列方法的 Python 库：先用多边形链近似时间序列，再将线段聚合成符号串，支持压缩、重构与符号化。包含 fABBA、原版 ABBA、共享 codebook 的 JABBA（多元/多序列）、量化版 QABBA、定点版 XABBA，以及图像压缩示例。通过 pip/conda 安装，支持 Linux/Windows/macOS，要求 Python>=3.9；从源码构建需 Cython 与 C 编译器，也可设 FABBA_NO_EXTENSIONS 免编译。实验代码需单独编译 Cython 扩展。附 JOSS 论文引用。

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

- fABBA 通过排序与提前终止减少计算，无需预先指定符号数
- JABBA 支持多序列共享 codebook，用于分类等下游任务
- 提供 compress/digitize/inverse_transform 等分步与往返 API
- 另有仓库 cabba 提供 C++ 实现

## 适用场景

- 时间序列压缩与数值重构
- 分类/聚类前的符号化降维特征提取
- 多变量时间序列共享 codebook 符号化
- 图像数据压缩实验

## 场景标签

 · 领域:机器学习/时间序列分析

## 证据(README 行号)

> L43: The ABBA methods provide a fast and accurate symbolic approximation of temporal data, making them well-suited for t
> L54: This checkout requires Python >= 3.9. Runtime and build dependencies are declared
> L63: Download this repository:

## 星数曲线

```mermaid
xychart-beta
    title "nla-group/fABBA 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-19"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-20 55 → 2026-12-19 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `85d4c033d98e` · [字段定义](../../DATASET.md)*
