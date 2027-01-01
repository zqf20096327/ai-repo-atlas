# PySymGym/PySymGym

⭐ 16 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/PySymGym/PySymGym) · [官网](https://pysymgym.github.io/PySymGym/) · 组织维护

**训练符号执行路径选择器模型的 Python 基础设施**

面向符号执行引擎的路径选择器训练基础设施：提供数据集构建、基于 SVM 与图结构的地图构建、模型训练运行及 Python 测试流程。仓库以 git 子模块方式组织多个组件，通过 uv 管理环境；工具链要求 Python 3.14、.NET SDK、JDK，另提供 GPU 安装说明，配套架构、使用、集成、数据集等文档。主要面向程序分析与机器学习交叉方向的研究者。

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

- 提供符号执行路径选择器的训练流程
- 支持 SVM 与地图构建及训练运行
- 以 git 子模块组织，uv 管理环境
- 提供架构、数据集、集成、API 等文档

## 适用场景

- 为符号执行引擎训练机器学习路径选择器
- 复现路径选择相关的实验研究
- 构建符号执行路径的数据集

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Python infrastructure to train path selectors for symbolic execution engines.
> L25: For toolchain prerequisites (Python 3.14, .NET SDK, JDK), GPU installation,

## 星数曲线

```mermaid
xychart-beta
    title "PySymGym/PySymGym 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `90dfafdb51ff` · [字段定义](../../DATASET.md)*
