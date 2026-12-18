# cognesy/instructor-php

⭐ 328 · PHP · MIT · 推送 2026-12-16 · [GitHub](https://github.com/cognesy/instructor-php) · [官网](https://instructorphp.com) · 组织维护

**PHP 开发者的 LLM 接入与结构化输出/Agent SDK 库**

面向 PHP 开发者的 LLM 工具库 monorepo，包含四个组件：Instructor（结构化数据提取，支持验证与自动重试）、Polyglot（统一推理 API，覆盖 20+ 提供商，含异步批量推理、嵌入与类型化决策 API）、Retrieval（向量存储、文档索引与 RAG 上下文组装，支持内存/Qdrant/Pgvector 后端）、Agent SDK（工具调用、子代理、会话管理等）。另提供 Laravel 与 Symfony 一方集成包，通过 Composer 安装，可脱离框架使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Polyglot 统一推理 API 支持 20+ LLM 提供商，可切换而无需改写请求代码
- 结构化输出支持 Json/JsonSchema/Tools/MdJson 多种提取模式，含验证与失败自动重试
- Agent SDK 支持自定义工具、生命周期钩子、子代理、会话管理与事件观测
- 提供 Laravel 与 Symfony 一方集成包及 100+ 文档示例

## 适用场景

- 在 PHP 项目中以类型化类接收 LLM 结构化输出，避免手写 JSON 解析
- 统一接口调用多家 LLM 提供商并在其间切换
- 用向量存储与检索组件组装 RAG 上下文
- 构建带工具调用与子代理的 agent 应用

## 场景标签

`Agent 框架` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: This monorepo contains a set of dev-friendly, framework agnostic components offering 4 main capabilities:
> L228: Instructor ecosystem uses Polyglot as an unified inference API layer supporting 20+ LLM providers.
> L325: Instructor simplifies LLM integration in PHP projects. It handles the complexity of extracting structured data fro

## 星数曲线

```mermaid
xychart-beta
    title "cognesy/instructor-php 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-18"]
    y-axis "stars" 327 --> 330
    line [329, 328, 328]
```

2026-11-19 329 → 2026-12-18 328（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ddb43dd17036` · [字段定义](../../DATASET.md)*
