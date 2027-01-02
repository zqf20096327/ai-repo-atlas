# InferMatrixLab/vllm-rlt

⭐ 249 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/InferMatrixLab/vllm-rlt) · 组织维护 · 中文 README

**基于 vLLM 的循环 Transformer 推理插件，支持循环级调度**

vLLM-RLT 是一个 vLLM 插件，用于服务在 token 前向中重复执行同一层块的循环语言模型。核心机制是连续深度批处理（CDB）：处于不同循环深度的请求可共享批次，调度器按操作粒度（Prelude/Core/Coda）规划并在 GPU 上执行，KV 分配复用 vLLM 基础设施。要求 Python 3.11–3.14 与 CUDA 平台，通过 quickstart 安装 vLLM v0.35.0rc0 与本插件，并以 OpenAI 兼容接口发送请求；列出多个已验证 checkpoint 及其各自行数配置。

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

- 循环级连续批处理：不同深度的请求可共享批次并独立推进
- 操作感知调度：按就绪状态、批次容量与派发时长选择 Prelude/Core/Coda
- 自适应计算：支持固定深度、请求级解码深度与学习的逐 token 退出
- 复用 vLLM 的服务、执行基础设施、模型加载、算子与 KV 分配

## 适用场景

- 部署以循环 Transformer 为架构的语言模型推理服务
- 研究不同计算预算（解码深度）对延迟、吞吐与质量的影响
- 复现基准测试以对比原生 vLLM 全深度执行与 RLT 插件的开销

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: vLLM-RLT is a vLLM plugin for serving language models that repeat a block of
> L54: - **Native vLLM Integration** reuses
> L56: - **Loop-Level Continuous Batching**

## 星数曲线

```mermaid
xychart-beta
    title "InferMatrixLab/vllm-rlt 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 240 --> 252
    line [244, 248, 249, 251, 241, 242, 244, 245, 246, 247, 248, 249, 249]
```

2026-12-04 244 → 2027-01-02 249（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `73df63984aa8` · [字段定义](../../DATASET.md)*
