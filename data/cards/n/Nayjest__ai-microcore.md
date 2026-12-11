# Nayjest/ai-microcore

⭐ 112 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Nayjest/ai-microcore) · 个人维护

**为 Python 开发者提供的 LLM 与向量库适配层，简化 AI 应用开发**

面向 AI 应用开发者的 Python 库，提供对大语言模型 API 与向量数据库/语义搜索服务的适配接口，使服务可切换、业务逻辑与实现细节分离，仅通过配置即可在不同模型与补全模式间切换。核心功能包括 llm() 调用、Jinja2 提示模板渲染、texts.* 语义检索与文档存取，以及 LLM-agnostic 的 MCP 集成（可连接不支持 MCP 的服务商）。支持多种配置来源（configure/.env/环境变量）并提供 test-llm 配置校验命令。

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

- 适配多服务商与向量数据库，通过配置切换无需改应用代码
- LLM-agnostic MCP 集成：将 MCP 工具接入任何 LLM 后端
- 支持 CLI 方式推理（ollama/claude/gemini 等），无需 API key
- texts.* 提供语义检索与 ChromaDB 风格 where 过滤，支持 Chroma 与 Qdrant

## 适用场景

- 用统一接口开发 LLM 应用并自由切换模型服务商
- 为不带 MCP 的模型接入 MCP 工具构建 agent 循环
- 结合 ChromaDB/Qdrant 做语义检索与文档管理

## 场景标签

`Agent 框架` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: **MicroCore** is a collection of Python adapters for Large Language Models
> L23: Thanks to LLM-agnostic MCP integration,
> L305: ## API providers and models support

## 星数曲线

```mermaid
xychart-beta
    title "Nayjest/ai-microcore 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 107 --> 113
    line [108, 111, 112, 112]
```

2026-11-12 108 → 2026-12-11 112（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f13b2a41d46c` · [字段定义](../../DATASET.md)*
