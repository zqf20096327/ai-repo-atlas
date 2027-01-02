# Cloak121210/Drishi

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Cloak121210/Drishi) · [官网](https://huggingface.co/Cloak121210/Drishi_v0.9_50M) · 个人维护

**面向 ARM64 边缘设备的稀疏 SimHash 路由 LLM 架构与运行时**

Drishi 是从零构建的端侧推理架构：用冻结正交化 Rademacher SimHash 路由到 INT4 低秩微块，替代稠密 MLP 堆栈，配合 O(1) 旋转衰减状态混合器、轻量 MQA 注意力（per-row INT8）、Matryoshka 绑定 LM 头与 2-bit Hadamard 稀疏 KV-cache。运行时为零 pip/BLAS 依赖的单个 mmap 支持的 C++20 NEON 二进制。权重发布在 Hugging Face（50M/207M/310M），README 提供源码编译命令、聊天运行方式与校验测试脚本，并给出 BPB 基准与 ARM64 CPU 速度数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 C++20 NEON 二进制运行时，无 pip/BLAS 运行时依赖
- SimHash 路由 + INT4 微块 + per-row INT8 注意力的量化级联
- 权重与 DPR 校验文件托管在 Hugging Face（v0.8/v0.9）
- 提供本地 CPU 格式兼容测试与 CUDA+Triton GPU 测试脚本

## 适用场景

- 在 ARM64 边缘设备或手机（Termux）上本地运行小型 LLM
- 研究稀疏路由与极端量化对语言模型 BPB 的影响
- 复现/校验发布权重的数值一致性（DPR parity）

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: > Drishi engineered from scratch for fast, zero-dependency, on-device ARM64 CPU inference.
> L7: `Drishiシ` replaces dense quadratic MLP stacks with **frozen orthogonalized Rademacher SimHash compasses** routing in
> L9: Zero learned router weights. Zero MoE load-balancing bias hacks. Zero runtime pip/BLAS dependencies — just a single 

## 星数曲线

```mermaid
xychart-beta
    title "Cloak121210/Drishi 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bd25b531acf4` · [字段定义](../../DATASET.md)*
