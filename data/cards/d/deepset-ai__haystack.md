# deepset-ai/haystack

⭐ 27,325 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/deepset-ai/haystack) · [官网](https://haystack.deepset.ai) · 组织维护

**面向开发者的 LLM 应用编排框架，构建模块化 pipeline 与 agent**

Python 编写的开源 AI 编排框架，用于构建生产级 LLM 应用。核心机制是模块化 Pipeline/Agent 工作流，对检索、路由、记忆、生成提供显式控制，支持同步/异步运行与逐 token 流式输出。通过 pip 安装，也提供 Docker 镜像。模型与厂商无关，可集成多家服务与本地模型。提供企业支持产品线（Starter/Platform），默认收集匿名组件使用遥测，可在文档中了解退出方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 57,447 位贡献者
- 涨星:近 1 天 **+10**(自 20261016 起算)
- 安装:pypi 包 `haystack-ai` 月下载 566,454
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- 模块化 Pipeline 与 Agent 工作流，显式控制检索/路由/记忆/生成
- 原生异步支持，Pipeline 可同步或异步运行并流式输出
- 模型与厂商无关：集成 OpenAI、Mistral、Anthropic、AWS Bedrock、本地模型等
- Hayhooks 可将 pipeline 部署为 REST API 或 MCP server

## 适用场景

- 构建可扩展的 RAG 系统与语义搜索
- 搭建带工具调用与记忆的自主 agent
- 构建多模态应用与问答系统
- 把 pipeline 封装成 REST API 或 MCP server 部署

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: Haystack is an open-source AI orchestration framework for building production-ready LLM applications in Python.
> L12: Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.

## 星数曲线

```mermaid
xychart-beta
    title "deepset-ai/haystack 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 27090 --> 27346
    line [27111, 27118, 27122, 27127, 27131, 27140, 27152, 27161, 27172, 27168, 27176, 27182, 27194, 27204, 27212, 27215, 27224, 27237, 27249, 27259, 27272, 27273, 27289, 27296, 27301, 27315, 27325]
```

2026-11-26 27,111 → 2026-12-25 27,325（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `15251d47810d` · [字段定义](../../DATASET.md)*
