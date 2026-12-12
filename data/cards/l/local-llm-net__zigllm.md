# local-llm-net/zigllm

⭐ 13 · Zig · MIT · 推送 2026-12-11 · [GitHub](https://github.com/local-llm-net/zigllm) · [官网](https://zigllm.local-llm.net) · 组织维护

**用 Zig 从零构建 LLM 的教学实现，学习 transformer 原理**

zigllm 是 Zig 语言编写的 transformer 教学实现，按 6 个递进层次组织：从张量与内存管理、SIMD 线性代数与量化、神经原语、transformer 块，到 18 个模型家族的实现与推理（文本生成、采样、KV 缓存）。285+ 测试作为可执行文档，每个组件文档说明其原理。支持 GGUF 模型加载，兼容 llama.cpp 生态格式。需 Zig 0.14+，通过 zig build 运行测试与示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个递进学习层次：张量→线性代数→神经原语→transformer→模型→推理
- 实现 18 个模型家族（LLaMA、Mistral、GPT-2、Falcon、Mamba、BERT 等）
- 285+ 测试作为可执行文档，逐层讲解原理
- 支持 GGUF 模型加载与多种采样策略、语法约束生成

## 适用场景

- 通过亲手实现来理解 transformer 与 LLM 推理的各层原理
- 学习 Zig 在 SIMD、内存管理、comptime 等方面用于 ML 负载的写法
- 加载预训练 GGUF 模型并逐步阅读其推理路径

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: zigllm is an educational implementation of transformer architectures in Zig. It implements 18 model families (LLaMA
> L19: - **Learn transformers by building one.** Progressive architecture takes you from raw tensor ops to full text gener
> L21: - **Read real code, not slides.** 285+ tests serve as executable documentation. Each test demonstrates a concept an

## 星数曲线

```mermaid
xychart-beta
    title "local-llm-net/zigllm 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2026-12-12 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d3bbb544a9ae` · [字段定义](../../DATASET.md)*
