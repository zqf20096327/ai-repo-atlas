# InferMatrixLab/vllm-rlt

⭐ 248 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/InferMatrixLab/vllm-rlt) · 组织维护 · 中文 README

**基于 vLLM 的循环 Transformer 推理服务插件**

vLLM 插件形式的推理引擎，服务在单次 token 前向中重复执行同一层块的循环语言模型。核心机制为循环级连续批处理（CDB）：不同循环深度的请求共享批次，调度器按 Prelude/Core/Coda 操作粒度派发，复用 vLLM 的服务、执行基础设施、模型加载、算子与 KV 分配。面向使用循环/自适应深度模型的部署者，要求 CUDA 平台，Python 3.11–3.14，Apache 2.0 许可。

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

- 循环级连续批处理：不同循环深度的请求可共享批次
- 操作感知调度与混合深度批处理（含 prefill 与 decode）
- 自适应计算：固定深度、请求级解码深度、按 token 学习退出
- 原生 vLLM 集成，复用其服务与执行基础设施

## 适用场景

- 部署循环 Transformer / 循环语言模型检查点
- 研究可变解码深度对延迟、吞吐与质量的影响
- 在 vLLM 生态中以 OpenAI 兼容接口服务循环模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: vLLM-RLT is a vLLM plugin for serving language models that repeat a block of
> L41: vLLM's EngineCore coordinates the RLT scheduler and the GPU executor.
> L54: - **Native vLLM Integration** reuses

## 星数曲线

```mermaid
xychart-beta
    title "InferMatrixLab/vllm-rlt 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 239 --> 252
    line [240, 241, 244, 248, 249, 251, 241, 242, 244, 245, 246, 247, 248, 248]
```

2026-12-02 240 → 2026-12-31 248（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c1bf7cab6905` · [字段定义](../../DATASET.md)*
