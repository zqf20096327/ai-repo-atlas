# wwhenxuan/PySDKit

⭐ 230 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wwhenxuan/PySDKit) · [官网](https://pysdkit.readthedocs.io/en/stable/index.html) · 个人维护

**面向 Python 用户的信号分解算法库**

PySDKit 提供 EMD、VMD、MVMD 等信号分解算法的 Python 实现，接口仿照 Scikit-learn 的 fit_transform 风格，并附带 plot_IMFs 等可视化工具，支持一元信号、多通道信号与二维图像分解（EMD2D、BMEMD、EWT2D）。开发仅依赖 NumPy、SciPy、matplotlib，通过 pip 安装。README 标明项目仍在开发中，以论文与参考代码来源的表格列出计划复现的算法清单。适合需要将混合信号分解为本征模态函数（IMF）的研究与工程用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 EMD/EEMD/CEEMDAN/VMD/MVMD 等多种分解算法实现
- 仿 Scikit-learn 的 fit_transform 通用接口
- 支持多通道信号（MVMD 保持通道间模态对齐）与二维图像分解
- 内置 plot_IMFs 可视化与测试信号数据（test_vmd）

## 适用场景

- 将多频率混合信号分解为本征模态函数并做频谱可视化
- 对多通道录音做模态对齐的联合分解
- 复现论文中的信号分解算法进行科研对比

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L31: This project integrates simple signal processing methods, signal decomposition and visualization, and builds a gene
> L92: `PySDKit` is still under development. We are currently working on reproducing the signal decomposition algorithms i

## 星数曲线

```mermaid
xychart-beta
    title "wwhenxuan/PySDKit 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-17", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 226 --> 231
    line [227, 228, 229, 230, 230]
```

2026-12-02 227 → 2027-01-01 230（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `24809bd230bc` · [字段定义](../../DATASET.md)*
