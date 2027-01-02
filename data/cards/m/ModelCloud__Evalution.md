# ModelCloud/Evalution

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ModelCloud/Evalution) · [官网](https://x.com/Qubitium) · 组织维护

**多引擎 LLM 评测工具包：跑基准、比模型**

面向模型开发者的 LLM 评测工具包，支持 11 种推理引擎（Transformers、VLLM、SGLang、TensorRTLLM、OpenAICompatible、GPTQModel、OpenVINO、Tinygrad、LlamaCpp、ZML 等）与 153 个内置基准家族，覆盖推理、多语言、代码、长上下文、QA、困惑度、安全等类别。提供 Python API、YAML 配置、CLI 三种入口，支持双模型并排比较模式与沙箱化 Agentic 基准运行时；结果带版本映射以支持复现，核心依赖保持精简。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种推理引擎可切换，153 个内置基准家族
- Python/YAML/CLI 共享同一配置形态，支持 YAML 转 Python 代码
- 双模型并排比较模式输出合并摘要
- 带版本映射的可复现运行结果与 215 个 GPU 回归测试

## 适用场景

- 用统一接口在不同推理引擎上跑同一套基准
- 对两个模型/引擎做并排基准对比
- 评估模型的推理、代码、长上下文与安全能力

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Evalution is a modern LLM evaluation toolkit for fast, benchmark-faithful, multi-engine model evaluation. 🚀
> L38: - 🚂 Multi-engine out of the box: `Transformers`, `TransformersCompat`, `VLLM`, `SGLang`, `TensorRTLLM`, `OpenAIComp
> L44: - 🧼 Clean API: Python, YAML, CLI, single-model runs, and compare flows all share the same readable shape.

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/Evalution 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-04 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `36fd745174de` · [字段定义](../../DATASET.md)*
