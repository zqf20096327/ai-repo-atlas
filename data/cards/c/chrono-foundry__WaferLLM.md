# chrono-foundry/WaferLLM

⭐ 131 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/chrono-foundry/WaferLLM) · 组织维护

**面向晶圆级 AI 加速器的 LLM 推理系统**

面向晶圆级（wafer-scale）AI 加速器的 LLM 推理系统，基于 PLMR 硬件模型设计晶圆级并行策略，提供 MeshGEMM/MeshGEMV 核实现与定制的片上通信库（comm_lib），覆盖 Prefill 与 Decode 阶段模块。代码针对 Cerebras WSE-3 与 SDK 2.10.0，可在 SDK 模拟器上编译运行，附 benchmark.sh 用于复现论文结果；WSE-2/SDK 1.x 的原始评测结果保留为参考。OSDI 2025 论文的配套实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首个晶圆级 LLM 推理系统（自述），含 PLMR 硬件模型与晶圆级并行
- MeshGEMM 与 MeshGEMV 晶圆尺度核实现及定制通信库 comm_lib
- 支持 Cerebras SDK 2.10.0 模拟器本地运行与 WSE-3 实机运行
- benchmark.sh 复现论文 8B-4K-256 设备配置结果

## 适用场景

- 在 Cerebras 晶圆级加速器上运行 LLM 推理内核
- 在 SDK 模拟器上开发与验证晶圆尺度 GEMM/GEMV 内核
- 复现 OSDI 2025 论文的性能评测结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # WaferLLM: Large Language Model Inference at Wafer Scale
> L11: We introduce WaferLLM, the first wafer-scale LLM inference system. WaferLLM is guided by a novel PLMR model (pronou
> L52: 1. **`run_sim.sh`** - Compile and run on the Cerebras SDK 2.10.0 simulator (use small configs)

## 星数曲线

```mermaid
xychart-beta
    title "chrono-foundry/WaferLLM 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 130 --> 132
    line [131, 131]
```

2026-12-17 131 → 2026-12-20 131（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `38d1e9d7c472` · [字段定义](../../DATASET.md)*
