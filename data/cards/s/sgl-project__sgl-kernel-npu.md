# sgl-project/sgl-kernel-npu

⭐ 223 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sgl-project/sgl-kernel-npu) · 组织维护 · 中文 README

**为 SGLang 提供 NPU 推理算子的内核库**

面向华为 Ascend NPU 的 SGLang 推理算子库，提供注意力、MoE 路由、归一化与采样等算子，通过 sgl_kernel_npu.operators 按领域导入 Python API。需在 Linux 上配合 CANN 工具链、CMake 与 torch_npu 从源码编译 wheel，支持按架构版本（2201/3510）、单算子编译、并行构建与 ccache 缓存；releases 页提供预编译包，另含 DeepEP、Torch Memory Saver 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 attention、MoE 路由、归一化、采样等 NPU 推理算子
- 支持按目标架构选择 arch-version（2201/3510）与单算子编译
- 并行构建、--bin_deps 预编译三方库、ccache 缓存加速构建
- 仓库另含 DeepEP 与 Torch Memory Saver 组件的独立 wheel

## 适用场景

- 在 Ascend NPU 上为 SGLang 部署推理算子
- 为特定 NPU 架构自行编译匹配的 wheel 包
- 开发与贡献新的 NPU 算子

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: SGLang-Kernel-NPU provides NPU inference operators for SGLang, including attention, mixture-of-experts routing, norm
> L9: Use the **repository-root `setup.py`** to build `sgl-kernel-npu`. Start in the repository root on Linux with the CAN

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-kernel-npu 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 205 --> 224
    line [206, 208, 209, 210, 211, 214, 217, 218, 219, 218, 219, 221, 222, 223, 223]
```

2026-12-02 206 → 2027-01-01 223（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `264dafc77a03` · [字段定义](../../DATASET.md)*
