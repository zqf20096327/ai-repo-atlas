# Arize-ai/phoenix

⭐ 12,684 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/Arize-ai/phoenix) · [官网](https://arize.com/docs/phoenix) · 组织维护

**面向 AI 工程团队的 LLM 应用观测与评测平台**

Arize 开源的可自托管 AI 观测平台：基于 OpenTelemetry/OpenInference 对 LLM 应用做运行时追踪，利用 LLM 进行响应与检索评测，提供版本化数据集、实验跟踪、Playground 提示优化与对比、提示版本管理，内置用于调试 trace 与迭代提示的 PXI agent，并可通过 /mcp 端点接入 Claude Code、Cursor 等 MCP 客户端。安装途径包括 pip/conda/uvx、Docker 镜像与 Helm/Kubernetes 部署，另提供 Python 与 TypeScript 客户端、评测、OTel 子包。Arize 另提供托管平台 Arize AX，二者共用同一套 instrumentation。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenTelemetry 的 LLM 应用运行时追踪
- 用 LLM 做响应与检索评测（arize-phoenix-evals）
- 版本化数据集、实验跟踪与 Playground 提示对比
- Remote MCP Server 支持从 Cursor/Claude Code 查询 traces、datasets、experiments

## 适用场景

- 追踪并调试 LLM 应用与 agent 的调用链路
- 对提示、模型与检索变更做实验与评测
- 自托管部署 LLM 可观测平台
- 在编码 agent 中直接查询应用的 traces 与数据集

## 场景标签

`LLM 可观测性` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L49: Arize Phoenix is Arize's open-source AI observability platform designed for experimentation, evaluation, and troubl
> L51: - **_Tracing_** - Trace your LLM application's runtime using OpenTelemetry-based instrumentation.
> L62: Phoenix is vendor and language agnostic with out-of-the-box support for popular frameworks (OpenAI Agents SDK, Clau

## 星数曲线

```mermaid
xychart-beta
    title "Arize-ai/phoenix 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 12297 --> 12719
    line [12332, 12347, 12357, 12366, 12369, 12375, 12387, 12426, 12445, 12463, 12471, 12482, 12500, 12521, 12531, 12541, 12551, 12561, 12578, 12609, 12622, 12630, 12638, 12648, 12670, 12684]
```

2026-11-18 12,332 → 2026-12-17 12,684（+352）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `61f9322b9c40` · [字段定义](../../DATASET.md)*
