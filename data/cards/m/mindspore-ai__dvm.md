# mindspore-ai/dvm

⭐ 206 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/mindspore-ai/dvm) · 组织维护 · 中文 README

**面向动态工作负载的微秒级 AI 算子实时编译框架**

DVM（Device Virtual Machine）在运行时按具体 shape 编译与执行手写或融合算子，原生支持动态 shape、动态图与 eager 模式下的算子融合，也覆盖静态图融合与自定义算子场景。宿主编译器将算子图翻译为 tile 级字节码，由设备虚拟机解释执行；提供 Python 与 C++ 接口。被 MindSpore 与 TorchNPU 用于图模式和 eager 模式的自动算子融合。支持华为 Ascend NPU（c220/c310）与算力 7.0 以上的 NVIDIA GPU；Linux 环境从源码构建，Ascend 后端需 CANN 8.5+。每季度发布一个稳定版本。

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

- 运行时按具体 shape 编译算子，支持动态 shape 与 eager 融合
- tile 级字节码 + 设备虚拟机解释执行
- Python 与 C++ 双接口，可接入下游框架编译执行路径
- 支持 Ascend NPU 与 NVIDIA GPU（算力 7.0+），提供 torch_dvm 独立 wheel

## 适用场景

- 为动态 shape 模型在 Ascend NPU 上做自动算子融合
- 通过 torch_dvm 在 NVIDIA GPU 上对 eager 模式 CUDA 算子自动融合
- 用 @dvm.kernel 编写自定义算子与融合计算

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: DVM (Device Virtual Machine) is currently the industry's only framework for microsecond-scale real-time AI operator
> L25: used by downstream AI frameworks including MindSpore and
> L34: - **Compilation for runtime shapes:** Generate operators using the shapes available at execution time, enabling

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/dvm 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 97 --> 219
    line [107, 114, 115, 124, 125, 128, 132, 135, 139, 150, 154, 156, 165, 200, 209, 206, 206]
```

2026-11-23 107 → 2026-12-22 206（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `407befd34d9d` · [字段定义](../../DATASET.md)*
