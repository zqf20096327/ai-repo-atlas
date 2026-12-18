# Arize-ai/phoenix

⭐ 12,700 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Arize-ai/phoenix) · [官网](https://arize.com/docs/phoenix) · 组织维护

**给 AI/LLM 应用做追踪、评测与实验的开源可观测平台**

Arize 开源的 AI 可观测性平台，面向 LLM 应用开发者提供追踪、评测、数据集管理、实验对比、Playground 调参与 prompt 版本管理。基于 OpenTelemetry/OpenInference 实现，与框架和 LLM 提供商无关，提供 Python/TypeScript 客户端子包。支持 pip/conda/uvx 本地运行，也可经 Docker Hub 镜像与 Helm chart 部署到容器或云端；内置 PXI 调试 agent 与远程 MCP server。托管生产平台由商业产品 Arize AX 提供。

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
- 利用 LLM 做响应与检索评测，支持版本化数据集与实验管理
- 提供 Python 与 TypeScript 子包（otel/client/evals/cli）
- 内置 PXI agent 与远程 MCP server，可接入 Claude Code、Cursor 等 MCP 客户端

## 适用场景

- 为 LLM 应用接入 OpenTelemetry 追踪并排查调用链问题
- 对 prompt、模型与检索变更做实验对比与评测
- 搭建版本化示例数据集用于实验与微调
- 通过 MCP 在编码 agent 中查询 traces/datasets/experiments

## 场景标签

`LLM 可观测性` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L49: Arize Phoenix is Arize's open-source AI observability platform designed for experimentation, evaluation, and troubl
> L62: Phoenix is vendor and language agnostic with out-of-the-box support for popular frameworks (OpenAI Agents SDK, Clau
> L139: Phoenix is built on top of OpenTelemetry and is vendor, language, and framework agnostic. For details about tracin

## 星数曲线

```mermaid
xychart-beta
    title "Arize-ai/phoenix 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 12312 --> 12735
    line [12347, 12357, 12366, 12369, 12375, 12387, 12426, 12445, 12463, 12471, 12482, 12500, 12521, 12531, 12541, 12551, 12561, 12578, 12609, 12622, 12630, 12638, 12648, 12670, 12684, 12700]
```

2026-11-19 12,347 → 2026-12-18 12,700（+353）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8b2a598031d3` · [字段定义](../../DATASET.md)*
