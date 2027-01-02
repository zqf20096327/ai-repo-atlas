# Tbench-AI/zero

⭐ 4 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Tbench-AI/zero) · [官网](https://tbench.in/zero) · 组织维护

**多后端 GPU kernel 编译器：一次编写，Z3 验证后编译到 CUDA/HIP/Metal 等**

Tbench Zero 是一个面向 AI/GPU 计算的源到源 AOT 编译器与语言：用户提供 `.zero` 语法的 kernel，编译器在生成代码前用 Z3 SMT 证明内存边界、对齐、整数安全与 barrier 一致性等性质，再输出零依赖的 CUDA C++、ROCm HIP、Metal、Vulkan SPIR-V 与 C11 文件。附带 15 个已验证的 LLM kernel 库、PyTorch/Rust/Go 互操作绑定、符号自动微分、异构 GPU 池化与 LSP/JSON 诊断工具链。提供预编译二进制安装脚本或离线源码构建，编译本身无需 GPU；NVIDIA H100 数据为实测，AMD/Apple/Vulkan/B200 目标在 CI 中经厂商编译器验证、物理实测待进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个硬件后端（cuda:sm90/sm90a、cuda:sm100、hip:gfx942、metal:apple、vulkan:spirv、cpu:c11）
- Z3 SMT 证明内存边界、对齐、数值前提与共享内存无竞态，可输出 .smt2 证明包
- 15 个已验证 LLM kernel（GEMM/WGMMA、softmax、flash_attn、adamw 等），全部通过差分测试
- PyTorch torch.library.custom_op 零拷贝接入、Rust FFI、Go cgo 绑定

## 适用场景

- 为 LLM 推理/训练编写需形式化验证的自定义 GPU kernel
- 同一份 kernel 代码编译到 NVIDIA、AMD、Apple Silicon 与 Vulkan 多后端
- 将验证过的 kernel 以零依赖 C ABI 接入 PyTorch 或 Rust 项目
- 混合 NVIDIA+AMD+Apple 集群的异构算力池化调度

## 场景标签

 · 领域:AI 基础设施/编译器

## 证据(README 行号)

> L5: Zero (`tbench-zero` v0.6.1) is a source-available Apache 2.0-NC (`LicenseRef-Apache-2.0-NC`) two-tier native AI/GPU 
> L45: |**1. `zero-core` Multi-Vendor Compiler**|`zero check --json`, `zero build`, `zero test`, `native/zeroc`, `compiler
> L90: ## Quickstart (1-Command Install or Offline Source Build, Zero GPU Required)

## 星数曲线

```mermaid
xychart-beta
    title "Tbench-AI/zero 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `61906267544a` · [字段定义](../../DATASET.md)*
