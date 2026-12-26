# NVlabs/sionna

⭐ 1,778 · Jupyter Notebook · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/NVlabs/sionna) · [官网](https://nvlabs.github.io/sionna/) · 组织维护

**面向通信系统研究的开源 Python 仿真库**

Sionna 是 NVIDIA 开源的 Python 库，用于通信系统研究，由三个包组成：Sionna RT（射线追踪器，用于无线电传播建模）、Sionna PHY（无线与光通信链路级仿真器）、Sionna SYS（基于物理层抽象的系统级仿真器）。PHY/SYS 要求 Python 3.11+ 与 PyTorch 2.9+，RT 依赖 Mitsuba 3，CPU 运行需 LLVM。支持 pip、源码、Docker 容器与虚拟环境安装，教程 notebook 可在 JupyterLab 或 Google Colab 中运行，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个包：Sionna RT（射线追踪）、Sionna PHY（链路级仿真）、Sionna SYS（系统级仿真）
- 支持 pip / 源码 / Docker / 虚拟环境多种安装方式
- 教程 notebook 可在本地 JupyterLab 或 Google Colab 运行
- Apache-2.0 许可，Sionna RT 源码位于独立 GitHub 仓库

## 适用场景

- 对无线或光通信系统做链路级仿真研究
- 用射线追踪建模无线电传播
- 基于物理层抽象进行系统级仿真
- 复现通信系统研究实验（reproducible research）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Sionna&trade; is an open-source Python-based library for research on
> L21: Sionna PHY and Sionna SYS require Python 3.11+ and PyTorch 2.9+. We recommend Ubuntu 24.04. Earlier versions of PyT

## 星数曲线

```mermaid
xychart-beta
    title "NVlabs/sionna 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1689 --> 1786
    line [1697, 1698, 1699, 1702, 1707, 1709, 1716, 1726, 1737, 1742, 1747, 1748, 1752, 1753, 1756, 1759, 1762, 1768, 1769, 1770, 1774, 1776, 1778]
```

2026-11-27 1,697 → 2026-12-26 1,778（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `034fab1474a4` · [字段定义](../../DATASET.md)*
