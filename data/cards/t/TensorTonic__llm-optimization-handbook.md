# TensorTonic/llm-optimization-handbook

⭐ 106 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/TensorTonic/llm-optimization-handbook) · [官网](https://www.tensortonic.com?utm_source=github&utm_medium=official&utm_campaign=llm-optimization-handbook) · 个人维护

**LLM 推理优化的学习路线图：48 主题 + 动手练习题**

面向理解 LLM 推理为何慢、各优化技术如何生效的学习路线图，覆盖 48 个主题、分七个阶段：推理基础、量化、KV 缓存与注意力、投机解码与 MoE、GPU 内核、批处理与并行、生产部署。每个主题链接到短解释与练习题，练习需用 Python、CUDA 或 Triton 实现（如量化器、注意力内核、批处理调度模拟）并通过测试验证。先决条件为熟悉 Python 与 transformer 基本原理，Stage 5 之前无需 GPU 编程经验。仅提供目录与学习路径，不含可安装软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个主题、七阶段覆盖推理全链路优化
- 每主题附动手练习题，以测试驱动验证实现
- CUDA 与 Triton 内核编写的渐进学习路径
- 含推理服务器自建、基准测试与延迟 SLO 成本优化主题

## 适用场景

- ML 工程师系统学习 LLM 推理优化
- 准备推理或 ML systems 面试
- 生产运维者对照清单排查已用库但未理解的优化点

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: This is a roadmap for making large language models faster, cheaper and smaller to run. It covers 48 topics across se
> L9: Every topic links to a short explanation and to practice problems where you implement the idea in Python, CUDA or Tr

## 星数曲线

```mermaid
xychart-beta
    title "TensorTonic/llm-optimization-handbook 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-28"]
    y-axis "stars" 101 --> 107
    line [102, 103, 104, 105, 106, 106]
```

2026-11-29 102 → 2026-12-28 106（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1538ee7ec839` · [字段定义](../../DATASET.md)*
