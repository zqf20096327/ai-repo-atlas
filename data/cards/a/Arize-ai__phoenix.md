# Arize-ai/phoenix

⭐ 12,776 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Arize-ai/phoenix) · [官网](https://arize.com/docs/phoenix) · 组织维护 · 中文 README

**给 AI agent 开发者做追踪、评估与改进的开源平台**

Phoenix 是一个开源平台，用于追踪、评估和改进 AI agent：记录每次运行中的模型调用、检索、工具调用与自有代码，提供 LLM/代码/内置/决策型评估器对线上流量持续打分，支持人工标注与用户反馈；将失败 trace 存为数据集示例，通过实验对比改动前后的分数，并支持在 CI 中把评估写成测试。基于 OpenTelemetry 构建，框架与语言无关，提供 Python/TypeScript 子包、MCP server、px CLI 及应用内 agent PXI。可用 pip/uvx 本地运行，也支持 Docker/Kubernetes 部署给团队使用。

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

- 基于 OpenTelemetry 的 agent 追踪：span 树、会话聚合、成本统计
- 项目评估器对线上 trace/span/session 实时打分，支持 LLM/代码/内置/决策评估器
- 数据集与实验机制：失败 trace 存为示例，对比改动对各项分数的影响
- 提供 Python/TypeScript 子包、MCP server、px CLI 与应用内 agent PXI

## 适用场景

- 追踪并定位 agent 生产运行中出错的步骤与 token 花费
- 把线上失败的运行存成数据集，实验验证 prompt 改动后再发布
- 在 CI 中运行评估测试，防止 agent 改动造成分数回退
- 为团队自托管部署一个 LLM 可观测与评估平台

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21:  Phoenix is an open-source platform to trace, evaluate, and improve AI agents.
> L30: Trace every agent run, and score it with evaluators, human annotation, and user feedback. Save the runs that fail a
> L139: Phoenix is built on OpenTelemetry and is vendor, language, and framework agnostic. Add the OpenInference instrumen

## 星数曲线

```mermaid
xychart-beta
    title "Arize-ai/phoenix 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12349 --> 12814
    line [12387, 12426, 12445, 12463, 12471, 12482, 12500, 12521, 12531, 12541, 12551, 12561, 12578, 12609, 12622, 12630, 12638, 12648, 12670, 12684, 12700, 12722, 12734, 12743, 12754, 12766, 12776]
```

2026-11-25 12,387 → 2026-12-24 12,776（+389）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `490be04d9158` · [字段定义](../../DATASET.md)*
