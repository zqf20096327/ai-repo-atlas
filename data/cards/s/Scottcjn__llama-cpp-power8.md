# Scottcjn/llama-cpp-power8

⭐ 123 · C · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Scottcjn/llama-cpp-power8) · [官网](https://rustchain.org) · 个人维护

**为 IBM POWER8 提供 llama.cpp 推理优化的补丁集**

针对 IBM POWER8 服务器提供 llama.cpp 的 POWER8 专属优化：vec_perm non-bijunctive collapse 核、PSE 硬件熵、dcbt 缓存预取辅助头文件，并附带 POWER9 内核路径与实验性 POWER10 MMA 补丁。面向在自有 POWER8 硬件上运行 LLM 推理的用户，通过克隆 llama.cpp 源码并以指定 CMake 标志编译使用；可选集成 IBM MASS 数学库。README 记录了 S824 上的基准数字，并声明 POWER9 对比数据未在真实 POWER8 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 vec_perm collapse、PSE、dcbt 预取等 POWER8 优化头文件
- 包含 POWER9 (ISA 3.0) 内核路径与实验性 POWER10 MMA Q4_K/Q6_K/MXFP4 补丁
- 可选启用 IBM MASS 数学库集成（GGML_USE_IBM_MASS 开关）
- 无 VSX 时自动回退到标量例程，保持通用 PowerPC 兼容

## 适用场景

- 在 IBM POWER8 服务器上本地运行量化 LLM 推理
- 为旧款 POWER 架构硬件构建 llama.cpp
- 在 POWER9/POWER10 上测试对应优化内核路径

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **AltiVec/VSX Optimized LLM Inference for POWER8**
> L10: Run your own models on your own hardware. This provides POWER8-specific optimizations for llama.cpp, enabling effic
> L73: ## Building llama.cpp for POWER8

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/llama-cpp-power8 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-19", "2027-01-01"]
    y-axis "stars" 122 --> 125
    line [123, 124, 123, 123]
```

2026-12-03 123 → 2027-01-01 123（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `57d91bd5d086` · [字段定义](../../DATASET.md)*
