# dmitryryabkov/local-ai-mac

⭐ 121 · MIT · 推送 2026-12-15 · [GitHub](https://github.com/dmitryryabkov/local-ai-mac) · 个人维护

**在 Apple Silicon Mac 上本地运行 LLM 与编码代理的实践指南**

一篇汇总自互联网散落资料的 Mac 本地 AI 指南，覆盖推理引擎选型（MLX-LM 与 llama.cpp 的对比维度包括 Metal API 优化、开发节奏、模型支持速度）、模型格式（MLX/GGUF）、稠密与 MoE 模型差异、量化级别与内存需求估算，以及 LM Studio 等服务器方案的取舍。面向具备 LLM 概念与系统配置基础的读者，目标是把闲置 Mac 改作本地 LLM 服务器，并配套一个自动化多数步骤的 agentic skill。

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

- MLX-LM 与 llama.cpp 在 Apple Silicon 上的机制差异说明
- Dense/MoE 参数量与内存、算力需求的对应关系
- Q8 到 Q3 量化级别的体积与精度损失对照
- 配套自动化指南步骤的 agentic skill

## 适用场景

- 把闲置 Mac 改造成本地 LLM 服务器
- 为本地推理选择引擎、模型格式与量化级别
- 规划本地运行编码代理的内存配置

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L2: This is a comprehensive guide on how to run AI models and coding agents locally on a Mac. I gathered various bits an
> L6: > ⚠️ This guide assumes familiarity with LLM concepts, inference engines, and basic system configuration. It is a go
> L18: # Part I - Architecture Decisions

## 星数曲线

```mermaid
xychart-beta
    title "dmitryryabkov/local-ai-mac 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 109 --> 122
    line [110, 111, 112, 114, 115, 116, 117, 118, 119, 120, 121, 121]
```

2026-11-24 110 → 2026-12-23 121（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ef9c8a59d1c8` · [字段定义](../../DATASET.md)*
