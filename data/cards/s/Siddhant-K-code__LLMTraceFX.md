# Siddhant-K-code/LLMTraceFX

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Siddhant-K-code/LLMTraceFX) · [官网](https://siddhantkhare.com/writing?q=Inference+lab) · 个人维护

**面向本地与 OpenAI 兼容 API 的 LLM 推理测量、验证与优化工具包**

证据优先的 LLM 推理工具包，覆盖本地模型与 OpenAI 兼容流式 API：将测量数据收进统一 ExperimentRecord 模式，用确定性工作负载校验模型输出，仅当结果满足显式策略时给出配置建议。支持 Apple Instruments/Metal 表、NVML/amdsmi 每次运行的 GPU 能耗、流量回放（九种格式）、基准结果导入、OTLP/Perfetto 导出，以及 GitHub Action 形式的性能门禁。基础安装无第三方运行时依赖，CLI 来自 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 ExperimentRecord 模式，每个数值携带单位与来源标注
- collect-mlx/collect-api/collect-ollama 与 vLLM、SGLang、llama.cpp、TensorRT-LLM、NVIDIA Dynamo 指标接入
- Perf gate GitHub Action 在回归超阈值时使 PR 失败，无法判定时输出 inconclusive
- verify-provider 校验同一模型的不同托管方质量一致性

## 适用场景

- 测量本地 Ollama 或 mlx_lm.server 上模型的延迟与任务通过率
- 在 CI 中对推理性能回归设置门禁
- 对比不同推理引擎在同一负载下的表现
- 核验托管供应商返回的模型质量是否变化

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L31: LLMTraceFX is an evidence-first inference toolkit for local models and
> L197: |Collect|`collect-mlx` on Apple silicon, `collect-api` for OpenAI-compatible streaming APIs, `collect-ollama` for 
> L204: |Verify and tune|Deterministic workload matrices graded row by row, your own workload packs, `tune` within one tar

## 星数曲线

```mermaid
xychart-beta
    title "Siddhant-K-code/LLMTraceFX 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cc5abb2c2de5` · [字段定义](../../DATASET.md)*
