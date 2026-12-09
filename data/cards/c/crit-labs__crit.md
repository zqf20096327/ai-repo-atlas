# crit-labs/crit

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**为编码 Agent 提供构建定制 LLM 推理引擎的工具包**

crit 是面向编码 Agent 的工具包，用于构建与优化针对特定 GPU 和目标 LLM 的高性能推理引擎。它提供运行时基础（请求调度、内存、文本、采样、模型文件读取）、以插件形式组织的推理加速策略条目、在本机调优的 GPU 内核模板，以及基于硬件物理极限的评测套件 crit-eval。引擎由 Agent 按候选逐轮构建，每步通过 CLI 记录来源哈希与开销。无预编译产物，内核与模型插件在用户机器上构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时核心 SDK：请求调度、内存预算、分词器、采样、结构化输出与 CUDA 后端
- 推理加速策略以插件条目组织，含消融机制测量每个插件的贡献
- GPU 内核以模板分发，在本机按模型 shape 调优并对照 FP64 参考校验
- crit-eval 测量 GPU 带宽与矩阵乘速率，给出引擎性能上限参照

## 适用场景

- 让编码 Agent 为自己的 GPU 与模型从零构建定制推理引擎
- 优化已有自研推理引擎的吞吐与长上下文表现
- 以统一的物理极限基准对比不同推理引擎的性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L14: **Your coding agent builds the engine; `crit` gives it the runtime, the techniques, the kernels and the measurement
> L90: |Engine ABI|Core's engine C ABI, which `crit_core_steps` exports for the engines Core's loader assembles|

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 16 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 43 --> 58
    line [45, 44, 45, 47, 48, 47, 48, 49, 50, 51, 52, 53, 54, 55, 57, 56]
```

2026-11-10 45 → 2026-12-09 56（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b2bc16831071` · [字段定义](../../DATASET.md)*
