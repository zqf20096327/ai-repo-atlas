# Scottcjn/llama-cpp-power8

⭐ 124 · C · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Scottcjn/llama-cpp-power8) · [官网](https://rustchain.org) · 个人维护

**为 IBM POWER8 提供 llama.cpp LLM 推理优化补丁**

为 llama.cpp 提供 POWER8 专属优化的补丁集，包含 POWER9 intrinsic 兼容层（power8-compat.h）、L2/L3 缓存驻留预取提示头文件与 AltiVec/VSX 基准测试程序。README 给出构建步骤（Ubuntu 20.04、GCC、CMake）、可选的 IBM MASS 数学库编译选项，以及在 IBM Power System S824 上的性能测试数据。属于 Proof of Physical AI 栈的一部分，与 RustChain 等项目关联。面向在 POWER8 服务器上本地运行 LLM 推理的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vec_perm 非双射折叠与 PSE 硬件熵优化
- DCBT 缓存驻留预取头文件用于注意力/矩阵乘权重复用
- 提供 AltiVec/VSX 性能基准测试程序
- 无 VSX 环境自动回退到标量路径以保持兼容

## 适用场景

- 在 IBM POWER8 服务器上本地运行量化 LLM 推理
- 为 POWER8 构建 VSX 向量化版 llama.cpp
- 评估 AltiVec/VSX 向量性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Run your own models on your own hardware. This provides POWER8-specific optimizations for llama.cpp, enabling effic
> L8: **AltiVec/VSX Optimized LLM Inference for POWER8**

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/llama-cpp-power8 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-18", "2026-11-20", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 122 --> 131
    line [130, 128, 126, 125, 124, 123, 124, 124]
```

2026-11-02 130 → 2026-12-07 124（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `136dcde65d85` · [字段定义](../../DATASET.md)*
