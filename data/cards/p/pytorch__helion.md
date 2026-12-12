# pytorch/helion

⭐ 1,017 · Python · BSD-3-Clause · 推送 2026-12-12 · [GitHub](https://github.com/pytorch/helion) · 组织维护

**编写 ML 内核的 Python 嵌入式 DSL，自动生成与调优**

Helion 是嵌入 Python 的领域专用语言，用于编写机器学习内核：内核以 PyTorch 操作表达 tile 运算，编译器自动推导配置空间并 autotune，同一内核可适配不同输入形状与硬件目标。支持 Triton、CuTe DSL、TileIR、Pallas、Gluon、Metal、FlyDSL 等多种代码生成后端，通过 HELION_BACKEND 环境变量或装饰器参数选择。自动处理张量索引、掩码、网格尺寸、参数管理等；README 提示 autotuning 耗时且生产部署建议使用预调优配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 PyTorch 操作表达 tile 运算的 Python 嵌入式 DSL
- 编译器自动生成配置空间并 autotune（数百个候选实现）
- 支持 Triton/CuTe/TileIR/Pallas/Gluon/Metal/FlyDSL 多后端
- 支持手动指定 config 跳过运行时 autotuning

## 适用场景

- 为特定算子编写跨 GPU 架构可移植的 ML 内核
- 减少手写 Triton 内核的样板代码
- 生产部署前做 ahead-of-time 配置调优

## 场景标签

 · 领域:ML 基础设施/内核开发

## 证据(README 行号)

> L10: **Helion** is a Python-embedded domain-specific language (DSL) for
> L12: as PyTorch operations over tiles; the compiler derives a configuration
> L27: |**Triton** (`triton`, default)|Stable|General-purpose GPU backend for NVIDIA and AMD; other targets require a comp

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/helion 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 978 --> 1017
    line [981, 984, 985, 986, 987, 988, 991, 994, 995, 997, 996, 997, 1002, 1004, 1006, 1008, 1012, 1013, 1014, 1014]
```

2026-11-13 981 → 2026-12-12 1,014（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d4afa9d00064` · [字段定义](../../DATASET.md)*
