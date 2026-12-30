# InferMatrixLab/vllm-rlt

⭐ 248 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/InferMatrixLab/vllm-rlt) · 组织维护 · 中文 README

**基于 vLLM 的循环 Transformer 推理服务插件**

vLLM 插件，用于服务在单次前向中重复同一层块的语言模型。核心机制是 Loop 级连续批处理（CDB）：处于不同循环深度的请求共享批次，调度器在 Prelude/Core/Coda 操作粒度上调度，vLLM 负责服务基础设施、KV 分配与模型加载，RLT 提供 GPU worker、runner 与模型适配器。支持固定深度、请求级解码深度与逐 token 学习退出。要求 Python 3.11–3.14，支持的检查点平台为 CUDA。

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

- Loop 级连续深度批处理：不同深度请求可混合组批
- 操作感知调度：按就绪度、批容量与派发年龄选择 Prelude/Core/Coda
- 复用 vLLM 服务、执行基础设施、算子与 KV 分配
- 支持异步执行、循环 CUDA Graphs 与 Inkling self-speculation

## 适用场景

- 服务循环（looped）Transformer 语言模型检查点
- 在不同计算预算下测量延迟、吞吐与质量
- 在 vLLM 生态内运行深度可变的推理请求

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: vLLM-RLT is a vLLM plugin for serving language models that repeat a block of
> L41: vLLM's EngineCore coordinates the RLT scheduler and the GPU executor.
> L47:  The vLLM-RLT plugin within vLLM. Blue shows RLT components, and gray shows the vLLM entry points and runtime infra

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b1271e36e5cc` · [字段定义](../../DATASET.md)*
