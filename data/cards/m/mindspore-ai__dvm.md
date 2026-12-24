# mindspore-ai/dvm

⭐ 206 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mindspore-ai/dvm) · 组织维护 · 中文 README

**面向动态负载的 AI 算子实时编译与融合框架**

DVM（Device Virtual Machine）是一个实时算子编译框架，在运行时按具体 shape 编译并执行手写或融合算子，原生支持动态 shape、动态图与 eager 模式下的算子融合，也支持静态图融合与自定义算子。硬件上覆盖华为昇腾 NPU（c220/c310 芯片架构）与算力 7.0 以上的 NVIDIA GPU。下游框架 MindSpore 和 TorchNPU 调用它做自动算子融合，开发者也可通过 Python/C++ 接口表达自定义算子并将其集成到下游框架的编译执行路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时按具体 shape 编译算子，支持动态 shape 与 eager 执行融合
- host 编译器将算子图编译为 tile 级字节码，由设备虚拟机解释执行
- 提供 Python 与 C++ 接口，可集成进下游框架的编译执行路径
- 支持昇腾 NPU（c220/c310）与 NVIDIA GPU（compute capability ≥7.0）

## 适用场景

- 为昇腾/ NVIDIA GPU 上的深度学习训练推理做自动算子融合
- 用 @dvm.kernel 编写自定义算子并实时编译执行
- 在 PyTorch eager 模式下通过 torch_dvm 自动融合 CUDA 算子
- 为下游 AI 框架集成实时编译能力

## 场景标签

 · 领域:深度学习基础设施/编译器

## 证据(README 行号)

> L20: DVM (Device Virtual Machine) is currently the industry's only framework for microsecond-scale real-time AI operator
> L26: TorchNPU for automatic operator fusion in graph and eager modes.
> L41:  DVM into the compilation and execution paths of downstream frameworks.

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/dvm 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 105 --> 218
    line [114, 115, 124, 125, 128, 132, 135, 139, 150, 154, 156, 165, 200, 209, 206, 206]
```

2026-11-25 114 → 2026-12-24 206（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `543cc76b5091` · [字段定义](../../DATASET.md)*
