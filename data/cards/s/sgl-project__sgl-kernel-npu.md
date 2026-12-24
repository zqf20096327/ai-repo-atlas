# sgl-project/sgl-kernel-npu

⭐ 219 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sgl-project/sgl-kernel-npu) · 组织维护 · 中文 README

**面向昇腾 NPU 的 SGLang 推理算子库**

为 SGLang 在 NPU 上运行提供的推理算子库，覆盖注意力、MoE 路由、归一化和采样算子，通过 sgl_kernel_npu.operators 按域导入公开 API。需在 Linux 上配合 CANN 工具链、CMake 与 torch_npu 从源码构建 wheel，也提供按 NPU/CANN/PyTorch 版本匹配的预编译包，另含 DeepEP、Torch Memory Saver 等独立组件包。默认 arch 2201，arch 3510 需指定参数。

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

- 提供注意力、MoE 路由、归一化、采样等 NPU 推理算子
- 提供预编译 wheel，按 NPU/CANN/PyTorch/Python 版本匹配
- 支持单算子编译（--ops）与并行构建加速
- 仓库另含 DeepEP 与 Torch Memory Saver 组件包

## 适用场景

- 在昇腾 NPU 上为 SGLang 构建推理算子
- 为新 NPU 算子开发并编译 wheel
- MoE 模型的 token dispatch/combine 组件构建

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: SGLang-Kernel-NPU provides NPU inference operators for SGLang, including attention, mixture-of-experts routing, norm
> L7: ## Build and install the operator wheel

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-kernel-npu 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 203 --> 220
    line [204, 206, 208, 209, 210, 211, 214, 217, 218, 219, 218, 219, 219]
```

2026-11-25 204 → 2026-12-24 219（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8a106b2510d5` · [字段定义](../../DATASET.md)*
