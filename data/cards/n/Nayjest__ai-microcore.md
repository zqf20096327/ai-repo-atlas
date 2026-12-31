# Nayjest/ai-microcore

⭐ 117 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Nayjest/ai-microcore) · 个人维护

**面向开发者的 LLM 与向量库 Python 适配层库**

一组 Python 适配器，统一封装对大型语言模型与向量数据库/语义搜索 API 的调用，使服务可切换并将业务逻辑与实现细节分离；通过配置即可在补全/对话模型、OpenAI 兼容 API、CLI 推理工具、HuggingFace Transformers 本地模型间切换。内置 Jinja2 提示模板渲染、相似度搜索（Chroma/Qdrant）、LLM-agnostic 的 MCP 工具接入与多服务器工具发现，并提供 test-llm 配置校验命令。需 Python 3.10+，非 OpenAI API 的模型需安装各厂商专属包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM-agnostic 适配层：切换模型/服务不改应用代码
- MCP 工具接入任意 LLM 后端（含不支持 MCP 的 API 与 CLI 推理）
- texts 模块提供 Chroma/Qdrant 上的相似度搜索与文档存取
- test-llm 命令对 live API 校验配置文件

## 适用场景

- 在 Python 应用中以统一接口调用多家 LLM 并按配置切换
- 构建带提示模板与向量检索的 AI 应用
- 将 MCP 工具服务器接入不支持 MCP 的语言模型
- 通过本地 Transformers 或 CLI 工具做无 API key 推理

## 场景标签

`提示工程` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: **MicroCore** is a collection of Python adapters for Large Language Models
> L23: Thanks to LLM-agnostic MCP integration,
> L333: MicroCore supports major API providers via various chat completion / text completion APIs.

## 星数曲线

```mermaid
xychart-beta
    title "Nayjest/ai-microcore 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 107 --> 118
    line [108, 111, 112, 113, 114, 117, 117]
```

2026-12-02 108 → 2026-12-31 117（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8da7baf332e8` · [字段定义](../../DATASET.md)*
