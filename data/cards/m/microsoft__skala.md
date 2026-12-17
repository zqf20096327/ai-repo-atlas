# microsoft/skala

⭐ 278 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/skala) · [官网](https://aka.ms/dft) · 组织维护

**面向DFT计算的深度学习交换相关泛函模型库**

微软研究院 AI for Science 开发的神经网络交换相关泛函：从电子密度特征预测交换相关能量，约38.5万参数，发布版提供 skala-1.1/1.0 检查点，通过 load_functional 加载。仓库含 Python 包、可训练模型定义、GauXC 集成、基准测试与 C++/Fortran 编译示例。支持 PySCF、GPU4PySCF 与 ASE 三种接口，GPU 上开销接近半局域 DFT，CPU 上小分子体系存在开销。官方模型加载时自动校验 SHA-256 哈希。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于深度学习的交换相关泛函，约38.5万参数
- 提供 PySCF、GPU4PySCF、ASE 三种使用接口
- 支持 Linux 与 macOS Apple Silicon，Python 3.11–3.13
- 官方模型加载前自动进行 SHA-256 完整性校验

## 适用场景

- 量子化学计算中用 Skala 替代传统泛函进行 SCF 计算
- 分子体系的能量、力与几何优化工作流
- 将 Skala 通过 GauXC 集成到第三方 DFT 代码

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: Skala is a neural network-based exchange-correlation functional for density functional theory (DFT), developed by Mi
> L20: 1. `skala/` is the only published Python package. It contains the runtime needed to load released checkpoints and u

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/skala 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-16", "2026-12-17"]
    y-axis "stars" 273 --> 278
    line [274, 275, 276, 275, 276, 277, 277]
```

2026-11-18 274 → 2026-12-17 277（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9e6ea84c3e25` · [字段定义](../../DATASET.md)*
