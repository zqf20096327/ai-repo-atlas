# ctxflow-sh/ctxflow-edge

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ctxflow-sh/ctxflow-edge) · [官网](https://ctxflow.sh) · 组织维护

**给 AI agent 上下文链路做可观测性的 OpenTelemetry SDK**

ctxflow 的客户端 SDK 仓库：面向使用检索上下文的 agent（RAG、工具、MCP 服务器），通过标准 OpenTelemetry 协议发送 trace，回答每次 turn 检索了什么、交付了什么、做了什么、上下文是否仍然有效四个问题，用 artifact 把 ingestion 步骤与 agent turn 关联。提供 Python（3.11+）、Node.js（22.15+）、PHP（8.2+）多语言 SDK，及 LangChain 中间件、Haystack 一行插桩、Laravel Prism GenAI span 与可选 Collector 分发版。默认发送提示词与 chunk 原文，数据不得出网时提供自托管部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 端到端 OpenTelemetry：OTLP/HTTP、标准 OTEL_* 变量、无私有协议
- MCP 1.x/2.x 传播与 LlamaIndex/Docling/Unstructured ingestion span
- 兼容 OpenInference、OTel GenAI、OpenLLMetry 既有插桩，保留现有 tracing 栈
- 可选 Collector 分发版集中管理 API key，内置 Bearer token 校验与 TLS overlay

## 适用场景

- 追踪 RAG 应用的检索、chunk 分数与来源文档版本
- 排查 agent 工具调用失败与上下文过期问题
- 在 Laravel/PHP 技术栈接入 GenAI 可观测性
- 私有化部署 collector 后向任意 OTLP 后端导出 trace

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L24: ctxflow is an observability product for AI agents that work with retrieved context: RAG, tools and MCP servers. You
> L74: - **OpenTelemetry end to end.** OTLP/HTTP, standard `OTEL_*` variables, no proprietary protocol.

## 星数曲线

```mermaid
xychart-beta
    title "ctxflow-sh/ctxflow-edge 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `19d3637e0b1b` · [字段定义](../../DATASET.md)*
