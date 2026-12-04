# kYangLi/DeepH-dock

⭐ 43 · Python · GPL-3.0 · 推送 2026-11-02 · [GitHub](https://github.com/kYangLi/DeepH-dock) · [官网](https://docs.deeph-pack.com/deeph-dock) · 组织维护

**连接 DFT 计算与 DeepH 深度学习方法的接口工具包**

面向量子材料计算的模块化接口平台：将主流 DFT 软件（SIESTA、QE、OpenMX、FHI-aims、ABACUS）与 DeepH 深度学习哈密顿量方法对接，提供统一数据格式、数据预处理与后处理流水线、重叠矩阵计算、哈密顿量对称化和 KPM/Lanczos 快速对角化等高性能算法，含 MPI/线程多级并行的工具集。既可作为 DeepH-pack 套件的专用接口，也可独立作为 DFT 计算后处理工具。通过 pip 安装，提供 dock 命令行及 shell 自动补全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口层连接多个主流 DFT 软件包与 DeepH 工作流
- 为材料科学机器学习建立统一数据格式
- 高性能核心：结构自动生成、重叠矩阵计算、哈密顿量对称化、KPM/Lanczos 快速对角化
- click 库驱动的 CLI 与插件式子模块注册机制

## 适用场景

- 高通量材料电子结构数据的自动生成与处理
- 为神经网络模型准备标准化训练数据集
- 连接 DFT 计算与紧束缚模型参数化拟合

## 场景标签

 · 领域:计算材料学/第一性原理计算

## 证据(README 行号)

> L18: At the core of *DeepH-dock* is **a unified and flexible interface layer that seamlessly connects mainstream DFT pac
> L30: - **Multi-Software Compatibility:** Seamlessly bridges major DFT packages (e.g., SIESTA, QE, OpenMX, FHI-aims, ABAC

## 星数曲线

```mermaid
xychart-beta
    title "kYangLi/DeepH-dock 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-12-04"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-11-01 42 → 2026-12-04 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `24642fe63ed8` · [字段定义](../../DATASET.md)*
