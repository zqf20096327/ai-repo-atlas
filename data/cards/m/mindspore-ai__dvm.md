# mindspore-ai/dvm

⭐ 209 · C++ · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/mindspore-ai/dvm) · 组织维护 · 中文 README

**面向 AI 算子的微秒级实时编译执行框架，支持动态形状与 eager 模式**

DVM（Device Virtual Machine）是一个运行时算子编译框架：依据执行时的具体形状编译和执行手写或融合算子，原生支持动态形状与动态图下的高性能算子融合，同时覆盖静态图融合与自定义算子场景。核心机制包括按运行时形状生成算子、host 编译器生成 tile 级字节码由设备虚拟机解释执行、Python 与 C++ 双接口。被 MindSpore 与 TorchNPU 用作图模式与 eager 模式的自动算子融合后端。当前仅支持 Linux 系统与 Ascend/NVIDIA GPU 后端，需从源码构建。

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

- 运行时按具体形状编译算子，支持动态形状与 eager 执行的算子融合
- tile 级字节码由设备虚拟机解释执行计算
- 提供 Python（@dvm.kernel）与 C++ 双接口，可接入下游框架编译执行路径
- 通过 torch_dvm wheel 或 TorchNPU 与 PyTorch 集成

## 适用场景

- 为动态形状模型在 Ascend NPU 上做自动算子融合
- 用 @dvm.kernel 编写自定义算子并即时编译执行
- 在 PyTorch 训练/推理脚本中启用 eager 模式 CUDA 算子融合

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: DVM (Device Virtual Machine) is currently the industry's only framework for microsecond-scale real-time AI operator
> L26: used by downstream AI frameworks including MindSpore and
> L41: - **Python and C++ interfaces:** Express custom operators and fused computations through Python or C++, and integra

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/dvm 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 95 --> 219
    line [105, 107, 114, 115, 124, 125, 128, 132, 135, 139, 150, 154, 156, 165, 200, 209]
```

2026-11-17 105 → 2026-12-16 209（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3c7452e7584e` · [字段定义](../../DATASET.md)*
