# Arize-ai/phoenix

⭐ 12,561 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Arize-ai/phoenix) · [官网](https://arize.com/docs/phoenix) · 组织维护 · 中文 README

**LLM 应用的观测与评估平台：追踪、评测、实验、提示管理**

Arize 开源的 AI observability 平台，覆盖实验、评估与故障排查：基于 OpenTelemetry/OpenInference 的追踪、用 LLM 做响应与检索评测、版本化数据集、prompt/模型/检索变更的实验追踪、prompt 优化 Playground 与版本管理，并内置 PXI 调试 agent 和可被 Claude Code、Cursor 等 MCP 客户端连接的远程 MCP 服务器。可本地、容器或云端自托管；Arize 另提供托管平台 Arize AX，两者共用同一套 instrumentation。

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
- LLM 驱动的响应与检索评测工具（arize-phoenix-evals）
- 内置 PXI 调试 agent 与远程 MCP 服务器（/mcp 端点）
- 提供 Python/TypeScript 客户端、otel、evals 子包

## 适用场景

- 追踪并排查 LLM/agent 应用的调用链路
- 用数据集与实验对比 prompt、模型与检索方案变更
- 为 RAG 应用做相关性评测
- 在 Claude Code/Cursor 中直接查询 Phoenix 的追踪与数据集

## 场景标签

`LLM 可观测性` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L49: Arize Phoenix is Arize's open-source AI observability platform designed for experimentation, evaluation, and troubl
> L52: - **_Evaluation_** - Leverage LLMs to benchmark your application's performance using response and retrieval evals.
> L62: Phoenix is vendor and language agnostic with out-of-the-box support for popular frameworks (OpenAI Agents SDK, Clau

## 星数曲线

```mermaid
xychart-beta
    title "Arize-ai/phoenix 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 12168 --> 12596
    line [12203, 12238, 12252, 12263, 12274, 12288, 12304, 12320, 12332, 12347, 12357, 12366, 12369, 12375, 12387, 12426, 12445, 12463, 12471, 12482, 12500, 12521, 12531, 12541, 12551, 12561, 12561]
```

2026-11-08 12,203 → 2026-12-08 12,561（+358）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3fccdf8f9c32` · [字段定义](../../DATASET.md)*
