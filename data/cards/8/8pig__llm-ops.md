# 8pig/llm-ops

⭐ 13 · Python · 推送 2026-11-28 · [GitHub](https://github.com/8pig/llm-ops) · 个人维护 · 中文 README

**面向开发者的 AI 应用可视化编排开发平台（Agent/工作流/RAG）**

LLMOps 是一个 AI 原生应用开发平台：通过可视化方式编排单/多 Agent 与基于 LangGraph 的工作流，接入 RAG 知识库（PDF/Word/图片解析、向量+全文混合检索、Redis 缓存）与多家大模型，应用可发布为网页应用或带鉴权限额的开放 API。技术栈为 Flask + Vue 3 + Celery，存储用 PostgreSQL/Redis/Weaviate。工作流的代码节点交由独立沙箱执行（Dify Sandbox 或腾讯云 SCF），README 说明仓库主要用于学习与二次开发参考，未配置沙箱时代码节点直接报错。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Function Call 的单/多 Agent 运行框架与 LangGraph 可视化工作流编排
- Weaviate 向量检索 + 全文 + jieba 关键词混合召回，向量结果 Redis 缓存
- 兼容 OpenAI/DashScope/月之暗面/百度千帆，并支持本地 Ollama 向量模型（Qwen3-Embedding 0.6B/4B/8B）
- 工作流代码节点由独立沙箱（Dify Sandbox / 腾讯云 SCF）执行，含 AST 校验与超时控制

## 适用场景

- 可视化搭建问答、对话、数据分析类 AI 应用并发布为网页或 API
- 接入自有文档构建 RAG 知识库做混合检索问答
- 通过 OpenAPI Schema 一键导入自定义 API 作为 Agent 工具
- 在隔离沙箱中执行用户提交的工作流代码节点

## 场景标签

`Agent 框架` `多智能体` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L3: LLMOps 是一个开箱即用的 **AI 原生应用开发平台**：通过可视化方式编排 **智能体（Agent）** 与 **工作流（Workflow）**，接入 **知识库（RAG）** 与多款大模型，即可快速构建问答、对话、数据分析
> L11: - **可视化工作流**：基于 **LangGraph** 的图形化编排，复杂逻辑可视化构建、调试
> L20: - 兼容 **OpenAI / DashScope（通义）/ 月之暗面 / 百度千帆** 等主流大模型

## 星数曲线

```mermaid
xychart-beta
    title "8pig/llm-ops 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b23e04f27b41` · [字段定义](../../DATASET.md)*
