# stxnext/docspeaker

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/stxnext/docspeaker) · 组织维护

**模块化 RAG 平台：解析/分块/检索/生成策略可热插拔，本地与云端 LLM 皆可接入**

DocSpeaker 是一个模块化 RAG 平台，将 Parsing、Chunking、Retrieval、Generation 各阶段实现为通过配置组装的热插拔策略插件，基于 Registry Pattern 注册（如 rag_simple、rag_hyde 等检索策略）。构建在 LlamaIndex 之上，全部 LLM 与嵌入流量经 LiteLLM 路由，支持本地模型（Ollama 运行 DeepSeek R1、Bielik）与云服务商，生产部署为 Docker Compose 微服务栈，含 FastAPI 后端、React 前端、Celery worker、PGVector 向量存储及 Phoenix/Grafana/Prometheus 可观测组件，NeMo Guardrails 为可选 profile。面向开发者，需要设置多个必需环境变量才能启动。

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

- 每个流水线阶段（解析/分块/检索/生成）均为可热插拔的策略插件
- 全部 LLM 与嵌入流量经 LiteLLM 路由，本地与云端均可接入
- Docker Compose 微服务栈内置 PGVector、Redis、Phoenix 可观测性
- NeMo Guardrails 内容护栏以可选 profile 启用

## 适用场景

- 搭建检索策略可自由组合替换的文档问答系统
- 在本地运行 DeepSeek R1/Bielik 等模型进行 RAG
- 对 RAG 流水线做 LLM 追踪与指标监控

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L20: A modular **Elastic RAG Architecture**: every pipeline stage (Parsing, Chunking, Retrieval,
> L22: with local LLMs (Ollama / DeepSeek R1, Bielik) and cloud providers. All LLM and embedding traffic
> L24: control-plane layer. Production deployment runs as a Docker Compose stack of microservices.

## 星数曲线

```mermaid
xychart-beta
    title "stxnext/docspeaker 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 8 --> 16
    line [9, 12, 13, 14, 15, 15]
```

2026-12-12 9 → 2026-12-19 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `abeb878926a9` · [字段定义](../../DATASET.md)*
