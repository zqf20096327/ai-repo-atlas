# mindspore-ai/dvm

⭐ 206 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mindspore-ai/dvm) · 组织维护 · 中文 README

**面向动态工作负载的微秒级实时算子编译执行框架**

DVM 在运行时按具体 shape 编译并执行深度神经网络中的手写或融合算子，原生支持动态 shape、动态图与 eager 模式下的算子融合，也覆盖静态图融合等常规优化。通过 host 编译器将算子图翻译为 tile 级字节码，由设备虚拟机解释执行。提供 Python 与 C++ 接口，已被 MindSpore 和 TorchNPU 用于图模式与 eager 模式的自动算子融合。硬件支持华为 Ascend NPU（c220/c310）与 NVIDIA GPU；按季度发布稳定版本。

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

- 运行时按执行期 shape 编译算子，支持动态 shape 与 eager 融合
- tile 级字节码由设备虚拟机解释执行计算
- Python 与 C++ 双接口，可集成到下游框架的编译执行路径
- 支持 Ascend NPU 与 NVIDIA GPU（计算能力 7.0+）

## 适用场景

- 为动态 shape 模型做实时算子融合以降低端到端耗时
- 通过 @dvm.kernel 用 Python 表达自定义算子
- 在 PyTorch 训练/推理脚本中引入 torch_dvm 自动融合 CUDA 算子
- 为 MindSpore/TorchNPU 类框架提供后端编译能力

## 场景标签

 · 领域:深度学习基础设施/编译器

## 证据(README 行号)

> L20: DVM (Device Virtual Machine) is currently the industry's only framework for microsecond-scale real-time AI operator
> L25: used by downstream AI frameworks including MindSpore and
> L40: - **Python and C++ interfaces:** Express custom operators and fused computations through Python or C++, and integra

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/dvm 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-31"]
    y-axis "stars" 117 --> 217
    line [125, 128, 132, 135, 139, 150, 154, 156, 165, 200, 209, 206, 206]
```

2026-12-01 125 → 2026-12-31 206（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3a73dac1a7e5` · [字段定义](../../DATASET.md)*
