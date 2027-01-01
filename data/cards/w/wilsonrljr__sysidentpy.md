# wilsonrljr/sysidentpy

⭐ 527 · Python · BSD-3-Clause · 推送 2026-12-26 · [GitHub](https://github.com/wilsonrljr/sysidentpy) · [官网](https://sysidentpy.org) · 个人维护

**用 NARMAX 模型做系统辨识与时间序列预测的 Python 库**

构建于 numpy 之上的开源 Python 模块，用于系统辨识与时间序列预测中的 NARMAX 建模，覆盖 NARX、ARMAX、AR 等多种变体。提供模型结构选择算法（FROLS、MetaMSS、AOLS 等）、15 种以上参数估计方法、8 种基函数，并支持基于 PyTorch 的神经 NARX 与 scikit-learn/CatBoost 通用估计器组合。文档含 20 余个示例，作者另提供配套书籍。BSD-3 许可，支持 Linux/Windows/macOS，由个人积极维护。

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

- 模型结构选择算法：FROLS、MetaMSS、AOLS、UOFR、Entropic Regression 等
- 15 种以上参数估计方法与最多 8 种可组合基函数
- 基于 PyTorch 的神经 NARX 架构，支持 PyTorch 全部优化器与损失函数
- 实验性 Array API 支持（NumPy、PyTorch、array_api_strict，CuPy/JAX 兼容目标）

## 适用场景

- 对动态系统做非线性建模与参数估计
- 时间序列预测任务中构建 NARX/NARMAX 模型
- 复现论文中的 NARMAX 建模结果（SimulateNARMAX）
- 将 scikit-learn/CatBoost 模型包装为 NARX 配置

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: SysIdentPy is an open-source Python module for System Identification using **NARMAX** models built on top of **nump
> L28: - Build and customize nonlinear forecasting models.
> L81: |Model Simulation|You can reproduce results from papers easily with SimulateNARMAX class. Moreover, you can test pu

## 星数曲线

```mermaid
xychart-beta
    title "wilsonrljr/sysidentpy 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 525 --> 528
    line [526, 527, 526, 527, 527]
```

2026-12-02 526 → 2027-01-01 527（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `80b168cad376` · [字段定义](../../DATASET.md)*
