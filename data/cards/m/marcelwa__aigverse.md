# marcelwa/aigverse

⭐ 95 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/marcelwa/aigverse) · [官网](https://aigverse.readthedocs.io/) · 组织维护

**面向 EDA/ML 研究者的 Python 逻辑综合与 AIG 处理库**

以 Python 优先接口封装 EPFL Logic Synthesis Libraries（mockturtle/kitty/lorina）的 C++ 后端，提供 AIG 构建、逻辑优化（resubstitution/refactoring/rewriting/balancing）、SAT 等价性检查、随机与结构化电路生成、基准电路按需加载与缓存，以及 AIGER/Verilog/PLA 等格式读写。可选 adapters 扩展将 AIG 导出为 NetworkX 图与 NumPy 数组，供机器学习流程使用；还可调用用户自装的 ABC 可执行文件运行优化脚本。API 处于早期开发阶段，可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 封装 EPFL C++ 综合库，提供 Pythonic AIG 操作与优化接口
- 支持 AIGER/Verilog/PLA/Bench 等格式读写与 SAT 等价性检查
- 可选 adapters 导出 NetworkX 图与 NumPy 数组用于 ML 流程
- EPFL 基准套件按需下载并本地缓存

## 适用场景

- 在 Python 中构建、优化和验证逻辑电路
- 为图神经网络等 ML 模型生成逻辑电路图/数组数据
- 调用 ABC 优化脚本处理自研网络
- 加载 EPFL 基准电路做综合实验

## 场景标签

 · 领域:EDA/逻辑综合

## 证据(README 行号)

> L20: `aigverse` is an open-source infrastructure project that brings mature logic synthesis capabilities into
> L41: - **ML/Data Science Interoperability**: Optional adapters for graph and array representations used in Python data
> L375:   title     = {{aigverse}: A Unified Infrastructure for Machine Learning-Driven Logic Synthesis},

## 星数曲线

```mermaid
xychart-beta
    title "marcelwa/aigverse 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 89 --> 96
    line [90, 91, 92, 93, 94, 95, 95]
```

2026-11-12 90 → 2026-12-11 95（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `0895edc8360a` · [字段定义](../../DATASET.md)*
