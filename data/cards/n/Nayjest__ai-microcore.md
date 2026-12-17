# Nayjest/ai-microcore

⭐ 112 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Nayjest/ai-microcore) · 个人维护

**为开发者提供的 LLM 与向量库 Python 适配层库**

面向 Python 应用的一组适配器集合，统一封装大语言模型与向量数据库/语义搜索 API 的访问，使服务可通过配置切换而不改动应用代码，并将业务逻辑与实现细节分离。核心函数包括 llm/allm 调用、Jinja2 提示模板渲染、texts.* 向量检索与文档存取；支持 MCP 工具接入任意后端（含不支持 MCP 的 API）、Python 函数作为工具、CLI 工具与 HuggingFace Transformers 本地推理。要求 Python 3.10+，按 PyPI 包安装或直接复制源码目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过配置在文本补全与对话补全模型间切换，不改动应用代码
- LLM-agnostic 的 MCP 集成：将 MCP 工具接入任意模型后端
- texts.* 提供向量库统一接口，支持 ChromaDB 与 Qdrant
- 支持 API 提供商、CLI 工具、HuggingFace Transformers 与自定义函数多种推理途径

## 适用场景

- 在不改动业务代码的前提下切换不同的 LLM 提供商或本地模型
- 为 AI 应用添加向量相似度检索与提示模板渲染
- 把 MCP 工具服务器接入不支持 MCP 的 API 提供商
- 通过外部 CLI 工具或本地 Transformers 模型做推理

## 场景标签

`提示工程` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: **MicroCore** is a collection of Python adapters for Large Language Models
> L23: Thanks to LLM-agnostic MCP integration,
> L305: ## API providers and models support

## 星数曲线

```mermaid
xychart-beta
    title "Nayjest/ai-microcore 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-10", "2026-12-17"]
    y-axis "stars" 107 --> 113
    line [108, 111, 112, 112]
```

2026-11-18 108 → 2026-12-17 112（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7437af506f15` · [字段定义](../../DATASET.md)*
