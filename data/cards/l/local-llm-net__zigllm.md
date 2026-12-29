# local-llm-net/zigllm

⭐ 13 · Zig · MIT · 推送 2026-12-23 · [GitHub](https://github.com/local-llm-net/zigllm) · [官网](https://www.local-llm.net) · 组织维护

**用 Zig 从零构建 LLM 的 6 课教学项目**

教学用途的 transformer 架构 Zig 实现：15 种模型架构（LLaMA、GPT-2、Mamba、BERT、MoE 等）分 6 个递进层级组织，每层只依赖下层，从张量运算讲到文本生成。368 个测试兼作可执行文档，示例含 SIMD 矩阵乘基准。限制：锁定 Zig 0.15.2，0.16+ 无法构建；4 个架构因依赖未完成模块不在构建内，GGUF 端到端推理尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 种模型架构实现，分 6 个递进学习层级
- 368 个测试作为可执行文档
- 20 种量化格式与 SIMD 向量化矩阵乘
- GGUF 格式读取器，遵循 llama.cpp 文件格式

## 适用场景

- 从张量运算到文本生成逐层学习 transformer 原理
- 阅读可测试的真实代码理解量化与采样机制
- 评估 Zig 用于 ML/推理工作负载的语言特性

## 场景标签

`推理引擎` `模型量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L18: zigllm is an educational implementation of transformer architectures in Zig. It implements 15 model architectures (
> L24: - **Learn transformers by building one.** Progressive architecture takes you from raw tensor ops to full text gener

## 星数曲线

```mermaid
xychart-beta
    title "local-llm-net/zigllm 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4005feedf84a` · [字段定义](../../DATASET.md)*
