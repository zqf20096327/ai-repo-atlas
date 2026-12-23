# sgl-project/sgl-kernel-npu

⭐ 219 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sgl-project/sgl-kernel-npu) · 组织维护 · 中文 README

**为 SGLang 在华为 NPU 上提供推理算子的 kernel 库**

面向 SGLang 的 NPU 算子库，提供注意力、MoE 路由、归一化、采样等推理算子，通过 `sgl_kernel_npu.operators` 按域导入公开 API。构建依赖 Linux 上的 CANN 工具链、CMake 3.20+、匹配版本的 PyTorch 与 torch_npu，宿主编译器需支持 C++17/20；按架构 2201/3510 选目标编译，releases 页提供预编译包。仓库另含 DeepEP（MoE token 分发）与 Torch Memory Saver 组件，各自产出独立 wheel。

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
- 公开算子 API 经 `sgl_kernel_npu.operators` 导入，impl="auto" 自动选择实现
- 支持 arch 2201/3510 两种 NPU 架构，可单算子编译（--ops）
- 仓库另含 DeepEP 与 Torch Memory Saver 独立组件包

## 适用场景

- 在 Ascend NPU 上运行 SGLang 推理所需算子
- 为 MoE 模型提供跨专家 token 分发与合并
- 管理 PyTorch 区域内的 NPU 显存分配

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: SGLang-Kernel-NPU provides NPU inference operators for SGLang, including attention, mixture-of-experts routing, norm
> L9: Use the **repository-root `setup.py`** to build `sgl-kernel-npu`. Start in the repository root on Linux with the CAN

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-kernel-npu 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 203 --> 220
    line [204, 206, 208, 209, 210, 211, 214, 217, 218, 219, 218, 219, 219]
```

2026-11-24 204 → 2026-12-23 219（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a808263036dd` · [字段定义](../../DATASET.md)*
