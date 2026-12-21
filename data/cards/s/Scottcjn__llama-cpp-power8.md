# Scottcjn/llama-cpp-power8

⭐ 123 · C · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Scottcjn/llama-cpp-power8) · [官网](https://rustchain.org) · 个人维护

**为 IBM POWER8 优化的 llama.cpp 推理补丁集**

为 llama.cpp 提供 POWER8 专属优化头文件与补丁：vec_perm 折叠内核、PSE、dcbt 缓存预取助手、POWER9/POWER10 路径，以及可选的 IBM MASS 库集成；需克隆上游 llama.cpp 后以 CMake 按给定参数编译。README 附 llama-bench 数据、VSX 基准测试工具、线程与内存对齐建议，并声明属于 Proof of Physical AI 技术栈的推理层。适用对象是在 POWER8 服务器上自行运行 LLM 的用户。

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

- 提供 POWER8 VSX/AltiVec 折叠内核与 dcbt 预取头文件
- 支持可选 IBM MASS 数学库集成（GGML_USE_IBM_MASS 开关）
- 提供 altivec_benchmark.c 性能基准与 P9 崩溃校验工具
- 含 POWER9 与实验性 POWER10 MMA 内核路径

## 适用场景

- 在 IBM POWER8 服务器上编译运行量化 GGUF 模型
- 对 POWER8/9/10 架构做向量内核基准测试
- 在老旧 PowerPC 硬件上自托管推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Run your own models on your own hardware. This provides POWER8-specific optimizations for llama.cpp, enabling effic
> L73: ## Building llama.cpp for POWER8
> L213: |**Inference**|**llama-cpp-power8** (this repo)|vec_perm collapse, PSE entropy, DCBT prefetch|

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/llama-cpp-power8 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-19", "2026-12-21"]
    y-axis "stars" 122 --> 127
    line [126, 125, 124, 123, 124, 123, 123]
```

2026-11-22 126 → 2026-12-21 123（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d85034e52c23` · [字段定义](../../DATASET.md)*
