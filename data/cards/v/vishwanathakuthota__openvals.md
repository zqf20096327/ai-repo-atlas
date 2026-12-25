# vishwanathakuthota/openvals

⭐ 121 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/vishwanathakuthota/openvals) · [官网](https://openvalidations.com) · 组织维护

**给企业用的 LLM 评测与信任基准框架**

面向企业部署前的 AI 评测平台：通过 CLI 运行基准测试，从准确性、一致性、事实性、延迟等多个维度评估模型，并输出自有的 Decision Reliability Score 与 Hallucination Probability Index 指标。附带 Dataset Validation CLI，对数据集做 schema、质量与重复检测并给出数据集健康分。支持并行执行、多模型对比排名与信任报告。以 Python 包经 pip 安装，主要通过 Ollama 等本地运行时评测本地/私有模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多维度评测引擎：accuracy、factuality、hallucination risk、latency 等
- Decision Reliability Score（DRS）与 Hallucination Probability Index（HPI）指标
- Dataset Validation CLI：schema/质量/重复检测与 Dataset Health Score
- 并行执行引擎与多模型对比、信任仪表盘报告

## 适用场景

- 部署前对比 GPT、Claude、Llama 等模型的可信度
- 验证运行在 Ollama/vLLM 上的私有企业 AI
- 采购前对厂商 AI 方案做基准测试
- 治理场景下生成 AI 就绪度报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: OpenVals is an enterprise-grade AI evaluation and trust platform designed to help organizations measure, compare, va
> L24: OpenVals is an AI Trust Intelligence Platform that helps enterprises evaluate, validate, benchmark, and govern AI s
> L170: pip install openvals

## 星数曲线

```mermaid
xychart-beta
    title "vishwanathakuthota/openvals 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-16", "2026-12-22", "2026-12-25"]
    y-axis "stars" 44 --> 128
    line [51, 52, 62, 58, 121, 121]
```

2026-11-26 51 → 2026-12-25 121（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7443c8ffca13` · [字段定义](../../DATASET.md)*
