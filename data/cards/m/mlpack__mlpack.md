# mlpack/mlpack

⭐ 5,747 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/mlpack/mlpack) · [官网](https://www.mlpack.org/) · 组织维护

**给 C++ 机器学习开发者的 header-only 多语言绑定 ML 库**

header-only 的 C++ 机器学习库，定位为机器学习领域的 LAPACK 式通用工具集，实现多种机器学习方法与函数，并附带命令行程序及 Python、Julia、Go、R 语言绑定。使用方式为安装头文件后 `#include <mlpack.hpp>` 并链接 Armadillo 编译。依赖 C++17 编译器、Armadillo、ensmallen 与 cereal；文档提供缩短模板编译时间的策略（按需包含头文件、extern template、预编译头等）。项目由 NumFOCUS 财政赞助，附 JOSS 论文引用要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- header-only C++17 库，安装后仅靠包含头文件即可使用
- 提供 CLI 程序及 Python/Julia/Go/R 绑定
- 支持神经网络序列化（需显式定义 MLPACK_ENABLE_ANN_SERIALIZATION）
- 由 NumFOCUS 财政赞助，采用开放治理模式

## 适用场景

- 在 C++ 生产环境中部署机器学习方法
- 为 Python/R/Julia/Go 程序接入 C++ 实现的机器学习算法
- 研究原型阶段的交互式 C++ notebook 实验

## 场景标签

 · 领域:机器学习基础库/科学计算

## 证据(README 行号)

> L16: **mlpack** is an intuitive, fast, and flexible header-only C++ machine learning
> L25: In addition to its powerful C++ interface, mlpack also provides command-line

## 星数曲线

```mermaid
xychart-beta
    title "mlpack/mlpack 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5728 --> 5749
    line [5729, 5731, 5732, 5733, 5735, 5736, 5738, 5739, 5741, 5740, 5741, 5744, 5746, 5747, 5748, 5747, 5747]
```

2026-11-25 5,729 → 2026-12-24 5,747（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c1e0ad181051` · [字段定义](../../DATASET.md)*
