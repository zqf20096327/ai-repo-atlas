# NVIDIA/cuEmbed

⭐ 51 · Cuda · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/cuEmbed) · 组织维护

**为 CUDA 开发者加速 embedding lookup 的核函数库**

header-only 的 CUDA 核函数库，面向推荐系统等场景中的 embedding lookup 操作：提供前向传播（fixed-hotness/CSR 索引）、反向传播（COO 索引，全量或压缩梯度）与索引变换（如转置）。通过 C++ 模板与编译期特化，以少量针对内存级并行优化的核覆盖多种 lookup 配置，目标是提高访存带宽利用率。以 CMake/CPM 引入源码使用，另提供 PyTorch ops 封装（含将 SGD/Adam 融合进反向的 FusedEmbeddingBag）及测试与基准工具。要求 nvcc 12.0+、C++17、Ampere+ GPU；项目仍在开发中，host API 保持稳定但 kernel API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- header-only 设计，核头文件可安全拷贝进其他库
- 前向/反向传播、索引变换等 lookup 操作，含 fused optimizer 的 PyTorch 封装
- 支持矩阵明确：fp32/fp16、int32/int64 索引、多种 reduction 类型
- 提供基准测试脚本与单测用例的手动基准工具

## 适用场景

- 在 CUDA 推荐系统/深度学习项目中集成高性能 embedding lookup
- 通过 PyTorch ops 在训练流程中使用 fused embedding bag
- 对 lookup 配置做带宽与参数基准测试

## 场景标签

 · 领域:GPU 计算基础设施/深度学习

## 证据(README 行号)

> L4: cuEmbed is an open-source, header-only CUDA kernel library that accelerates embedding lookup. It aims to achieve hig
> L58: ## PyTorch

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/cuEmbed 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-11-24 50 → 2026-12-23 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a573f4c74606` · [字段定义](../../DATASET.md)*
