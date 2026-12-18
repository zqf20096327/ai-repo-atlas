# pytorch/helion

⭐ 1,018 · Python · BSD-3-Clause · 推送 2026-12-17 · [GitHub](https://github.com/pytorch/helion) · 组织维护

**用 Python DSL 编写可自动调优的 ML GPU 内核**

Helion 是 PyTorch 官方维护的 Python 内嵌 DSL，用于编写机器学习内核：内核以 PyTorch 操作按 tile 表达，编译器自动推导配置空间并自动调优（autotune），使同一内核适配不同输入形状与硬件。支持多个代码生成后端（Triton 默认、CuTe DSL、TileIR、Pallas、Gluon、Metal、FlyDSL），自动处理张量索引、掩码、网格尺寸、循环归约等。README 提示生产部署建议使用预先调优的配置，因为运行时自动调优耗时约 10 分钟且资源占用较高。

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

- Python 内嵌 DSL，内核以 PyTorch 操作按 tile 表达
- 自动调优：自动搜索索引方式、tile 尺寸、循环展开、warp specialization 等配置
- 多后端代码生成：Triton/CuTe/TileIR/Pallas/Gluon/Metal/FlyDSL，覆盖 NVIDIA/AMD GPU、TPU、Apple GPU
- 支持显式指定配置跳过自动调优以缩短启动时间

## 适用场景

- 为不同输入形状和 GPU 硬件编写可移植的 ML 内核
- 用熟悉的 PyTorch 操作替代手写 Triton 内核代码
- 为 B200/B300 等 Blackwell GPU 生成优化内核
- 为生产环境预先生成固定调优配置

## 场景标签

 · 领域:ML 系统/内核编译

## 证据(README 行号)

> L10: **Helion** is a Python-embedded domain-specific language (DSL) for
> L16: ## Backends
> L27: |**Triton** (`triton`, default)|Stable|General-purpose GPU backend for NVIDIA and AMD; other targets require a comp

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/helion 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 985 --> 1021
    line [988, 991, 994, 995, 997, 996, 997, 1002, 1004, 1006, 1008, 1012, 1013, 1014, 1017, 1018, 1018]
```

2026-11-19 988 → 2026-12-18 1,018（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `141fd799842b` · [字段定义](../../DATASET.md)*
