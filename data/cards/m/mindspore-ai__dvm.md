# mindspore-ai/dvm

⭐ 209 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/mindspore-ai/dvm) · 组织维护 · 中文 README

**面向深度学习框架的微秒级实时算子编译执行引擎**

DVM 是一个实时 AI 算子编译器与设备虚拟机：在运行时按具体 shape 编译并执行手写或融合算子，原生支持动态 shape 与动态图下的算子融合，也覆盖静态图融合与自定义算子。提供 Python 与 C++ 接口，通过 torch_dvm wheel 或 TorchNPU 集成到 PyTorch，被 MindSpore 与 TorchNPU 用作图模式与 eager 模式的自动算子融合后端。硬件支持华为 Ascend NPU（c220/c310）与计算能力 7.0 以上的 NVIDIA GPU，Linux 环境从源码构建，季度发版。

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

- 运行时按执行 shape 生成算子，支持动态 shape 与 eager 执行的融合
- host 编译器将算子图编译为 tile 级字节码，由设备虚拟机解释执行
- Python 与 C++ 双接口，可表达自定义算子并接入下游框架编译执行路径
- 支持 Ascend NPU（c220/c310）与 NVIDIA GPU（compute capability ≥7.0）

## 适用场景

- 为 PyTorch/Ascend 训练推理自动融合算子以降低端到端时延
- 用 @dvm.kernel 编写并实时编译自定义算子
- 动态 shape 模型的高性能算子编译执行
- 通过 C++ API 将 DVM 集成到自有框架的编译执行链路

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L21: DVM (Device Virtual Machine) is currently the industry's only framework for microsecond-scale real-time AI operator
> L26: used by downstream AI frameworks including MindSpore and
> L30: DVM supports Huawei Ascend NPU hardware, covering the c220 and c310 chip architectures.

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/dvm 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 97 --> 219
    line [107, 114, 115, 124, 125, 128, 132, 135, 139, 150, 154, 156, 165, 200, 209, 209]
```

2026-11-19 107 → 2026-12-18 209（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fdba3ccf80c3` · [字段定义](../../DATASET.md)*
