# ArnauMiro/pyLowOrder

⭐ 37 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ArnauMiro/pyLowOrder) · [官网](https://arnaumiro.github.io/pyLowOrder/) · 组织维护

**面向 CFD 研究者的并行降阶建模库（POD/DMD/自编码器）**

面向大规模并行的降阶建模 Python 库，提供 POD、DMD、SPOD 等经典并行算法，以及用于模型降阶和代理建模的深度学习架构（如变分自编码器），所有模块支持 GPU。部署方式、文档与示例见其 wiki。相关论文覆盖并行实现、验证与 CPU/GPU 性能分析，并有气动噪声、尾迹动力学、结构疲劳寿命预测等应用案例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行 POD/DMD/SPOD 经典降阶算法
- 变分自编码器等深度学习降阶与代理建模架构
- 全部模块支持 GPU
- 配套论文、文档与示例（wiki）

## 适用场景

- 对 CFD 仿真数据做 POD/DMD 模态分解
- 构建流场代理模型用于气动优化
- 开展大规模并行降阶建模研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: pyLOM is a high-performance-computing enabled tool for massively parallel reduced order modelling. This tool includ
> L25: Eiximeno, B., Miró, A., Begiashvili, B., Valero, E., Rodriguez, I., Lehmkhul, O., 2025. PyLOM: A HPC open source re

## 星数曲线

```mermaid
xychart-beta
    title "ArnauMiro/pyLowOrder 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-27 36 → 2026-12-26 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ef8306ff8833` · [字段定义](../../DATASET.md)*
