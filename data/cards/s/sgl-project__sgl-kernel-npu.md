# sgl-project/sgl-kernel-npu

⭐ 210 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/sgl-project/sgl-kernel-npu) · 组织维护 · 中文 README

**为 SGLang 提供 NPU 推理算子的内核库**

SGLang-Kernel-NPU 提供 SGLang 在 NPU 上使用的推理算子，覆盖注意力、MoE 路由、归一化与采样，按域从 sgl_kernel_npu.operators 导入。基于仓库根目录 setup.py 构建 wheel，需 Linux 环境配置 CANN 工具链、C++17 编译器、CMake 3.20+ 及匹配的 PyTorch 与 torch_npu，支持 arch 2201/3510 两种目标架构；releases 页提供预构建包，legacy kernels 打包方式已标记废弃。另含 DeepEP、Torch Memory Saver 等独立组件的构建。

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
- 支持 arch 2201 与 3510 两种架构目标，可按算子 ID 单独编译
- releases 页提供预构建包，需匹配 NPU/CPU 架构/CANN/PyTorch/Python 版本
- 另含 DeepEP 与 Torch Memory Saver 独立组件

## 适用场景

- 在华为 NPU 环境下运行 SGLang 推理
- 为特定 NPU 架构构建定制算子 wheel
- MoE 模型的专家间 token 分发与合并（DeepEP 组件）

## 场景标签

 · 领域:AI 推理基础设施/算子库

## 证据(README 行号)

> L5: SGLang-Kernel-NPU provides NPU inference operators for SGLang, including attention, mixture-of-experts routing, norm
> L9: Use the **repository-root `setup.py`** to build `sgl-kernel-npu`. Start in the repository root on Linux with the CAN

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-kernel-npu 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 195 --> 211
    line [197, 196, 199, 200, 201, 202, 203, 204, 206, 208, 209, 210]
```

2026-11-02 197 → 2026-12-05 210（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `861791235bba` · [字段定义](../../DATASET.md)*
