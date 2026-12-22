# yoch/sparse-som

⭐ 20 · C++ · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/yoch/sparse-som) · [官网](https://sparse-som.readthedocs.io/) · 个人维护

**稀疏高维数据的快速 SOM 聚类：C++ CLI 与 Python 包**

面向稀疏高维数据（如文本）的 Kohonen 自组织映射实现：采用仅依赖非零值数量的快速算法，支持 online 与 batch 两种训练方式，batch 版本以 OpenMP 并行，运行时按 CPU 自动选择 AVX-512/AVX2/标量指令。提供 C++ 命令行工具（需自行编译，POSIX 系统）与 Python 包（pip 安装，Windows 亦支持），输入采用 LIBSVM 稀疏格式，另附分子指纹交互式演示与两篇论文引用条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对稀疏数据的快速算法，复杂度仅取决于非零值
- 支持 online 与 batch 两种 SOM 算法，batch 版 OpenMP 并行
- 运行时自动选择 AVX-512/AVX2/标量指令，结果与线程数无关
- CLI 与 Python 包（pip install sparse-som）双形态分发

## 适用场景

- 对 LIBSVM 格式的稀疏文本数据训练 SOM 并可视化
- 对分子指纹等高维稀疏特征做降维映射与邻域分析
- 需要比经典实现更快的稀疏数据聚类

## 场景标签

 · 领域:机器学习/无监督学习

## 证据(README 行号)

> L7: Efficient implementation of the Self-Organizing Map (SOM, Kohonen map) for sparse, high-dimensional data (e.g. text)
> L16: - Highly optimized for sparse data (LIBSVM format).
> L18: - Parallel batch implementation (OpenMP).

## 星数曲线

```mermaid
xychart-beta
    title "yoch/sparse-som 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ecd68bdff95b` · [字段定义](../../DATASET.md)*
