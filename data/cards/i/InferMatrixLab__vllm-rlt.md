# InferMatrixLab/vllm-rlt

⭐ 248 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/InferMatrixLab/vllm-rlt) · 组织维护 · 中文 README

**vLLM 插件：为循环 Transformer 提供循环级连续批处理推理服务**

作为 vLLM 插件运行的推理引擎，服务在单次前向中重复层块的语言模型。核心机制是循环深度批处理（CDB）：处于不同循环深度的请求共享批次，按循环粒度调度 Prelude/Core/Coda 操作，复用 vLLM 的服务、KV 分配与执行基础设施。支持固定深度、请求级解码深度与按 token 学习退出三种自适应计算模式。支持 Inkling、Ouro、Looped Qwen3.8、GLM-5.4 等 CUDA 平台上的检查点，提供 OpenAI 兼容接口。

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

- 循环级连续批处理：不同深度的请求可混合批次
- 原生集成 vLLM，复用其服务与 KV 分配设施
- 支持固定深度、请求级解码深度与学习型 per-token 退出
- 提供异步执行、循环 CUDA Graphs 与 Inkling self-speculation

## 适用场景

- 以 OpenAI 兼容接口部署循环 Transformer 检查点
- 对比原生 vLLM 全深度执行与 RLT 的性能开销
- 按请求调节解码循环数以研究算力预算对延迟与质量的影响

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: vLLM-RLT is a vLLM plugin for serving language models that repeat a block of
> L41: vLLM's EngineCore coordinates the RLT scheduler and the GPU executor.
> L54: - **Native vLLM Integration** reuses

## 星数曲线

```mermaid
xychart-beta
    title "InferMatrixLab/vllm-rlt 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 237 --> 252
    line [238, 240, 241, 244, 248, 249, 251, 241, 242, 244, 245, 246, 247, 248, 248]
```

2026-12-01 238 → 2026-12-30 248（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ac8097f84016` · [字段定义](../../DATASET.md)*
