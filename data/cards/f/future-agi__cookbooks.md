# future-agi/cookbooks

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/future-agi/cookbooks) · [官网](https://app.futureagi.com) · 组织维护

**Future AGI 技术栈的示例项目集，覆盖 AI 应用开发与评测**

收录 10 个将 Future AGI 与 TraceAI SDK 集成的示例用例，涵盖计算机操作 Agent、电商 Agent、RAG 问答、多 Agent 编排、面试转录分析、字体生成与搜索、LLM 支出监控等场景。示例普遍使用 TraceAI 做插桩与评测，并搭配 OpenAI 模型、LangChain/LangGraph、ChromaDB、Qdrant、LlamaIndex 等组件。仓库按目录组织各独立示例，含 workshop 形式的 RAG 质量退化诊断教程与可复现的运行数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个独立示例项目，覆盖 agent、RAG、评测与成本监控场景
- 各示例统一使用 TraceAI 做插桩（instrumentation）与评测
- 含 RAG 质量退化诊断 workshop，附带可复现的运行数据与 notebook
- 示例集成 OpenAI 模型、LangGraph、ChromaDB、Qdrant 等组件

## 适用场景

- 学习如何为 Agent/RAG 应用接入 TraceAI 插桩与评测
- 参考多 Agent 编排（LangGraph supervisor）的示例实现
- 按 workshop 复现 RAG 系统质量退化的诊断与修复流程
- 搭建 LLM 用量与预算监控告警流程

## 场景标签

`多智能体` `模型评测` `RAG` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L3: This repository contains example usecases integrating Future AGI and TraceAI SDK.
> L26: This example demonstrates an interview agent that transcribes audio interviews, generates summaries, stores them in

## 星数曲线

```mermaid
xychart-beta
    title "future-agi/cookbooks 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-28", "2026-12-29"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-30 28 → 2026-12-29 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `50d204d846a4` · [字段定义](../../DATASET.md)*
