# Arize-ai/phoenix

⭐ 12,901 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Arize-ai/phoenix) · [官网](https://arize.com/docs/phoenix) · 组织维护

**面向 agent 开发者的 AI 追踪、评估与改进开源平台**

Phoenix 是一个开源平台，用于追踪（trace）、评估（evaluate）和改进 AI agent。核心机制包括：基于 OpenTelemetry 的逐步 trace 记录（模型调用、检索、工具调用）、可对实时流量打分的 project evaluator（支持 LLM/代码/内置/决策评估器）、将失败 trace 存为数据集并运行实验对比变更效果、prompt 版本管理 playground，以及以 pytest/Vitest/Jest 形式写评估测试接入 CI。部署方式为 pip 安装、uvx 免安装运行或 Docker/Kubernetes 团队部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenTelemetry 的逐步 trace：模型调用、检索、工具调用、成本与 token 统计
- project evaluator 对实时流量打分，支持 LLM、代码、内置与决策评估器
- 数据集与实验机制：对比两次实验查看每个样本的得分变化
- 内置 MCP server、px CLI 与 PXI 应用内 agent 供编码 agent 查询数据

## 适用场景

- 排查 agent 生产运行中出错的步骤与耗时/token 分布
- 把生产中失败的 trace 沉淀为数据集，实验验证 prompt 或代码改动
- 在 CI 中运行评估测试，防止 agent 改动造成回退
- 多人协作标注 trace 并跟踪评分随时间的变化

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21:  Phoenix is an open-source platform to trace, evaluate, and improve AI agents.
> L30: Trace every agent run, and score it with evaluators, human annotation, and user feedback. Save the runs that fail a
> L141: Phoenix is built on OpenTelemetry and is vendor, language, and framework agnostic. Add the OpenInference instrumen

## 星数曲线

```mermaid
xychart-beta
    title "Arize-ai/phoenix 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12460 --> 12941
    line [12500, 12521, 12531, 12541, 12551, 12561, 12578, 12609, 12622, 12630, 12638, 12648, 12670, 12684, 12700, 12722, 12734, 12743, 12754, 12766, 12776, 12795, 12807, 12817, 12830, 12892, 12901]
```

2026-12-02 12,500 → 2027-01-01 12,901（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b12b6106e306` · [字段定义](../../DATASET.md)*
