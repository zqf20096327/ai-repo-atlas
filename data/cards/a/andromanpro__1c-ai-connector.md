# andromanpro/1c-ai-connector

⭐ 111 · 1C Enterprise · MIT · 推送 2026-12-13 · [GitHub](https://github.com/andromanpro/1c-ai-connector) · [官网](https://androman.pro) · 个人维护

**1С:Предприятие 的 AI 连接器扩展：聊天、RAG 与 MCP**

面向 1С:Предприятие 8.3 的扩展（cfe 文件安装），提供模型聊天、专家配置、代理循环、RAG 知识库（内置搜索或 Qdrant）、MCP 服务器（Streamable HTTP 与 stdio 代理）、错误日志 AI 分析与 Mermaid/PlantUML/Graphviz/BPMN 图表生成。要求 1С 8.3.27+ 与 БСП 3.1.10+，模型访问需请求机器可达。1.9.9 通过 1201 项 EDT 测试与 108 项角色权限检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API、Anthropic、Google Gemini、GigaChat、YandexGPT 接入
- 代理循环与 1С 代码内调用模型
- RAG 知识库（1С 内搜索或 Qdrant）与 MCP 客户端/服务器
- 错误日志监控与代码审计器（默认关闭源码读取权限）

## 适用场景

- 在 1С 中对比合同条款、检索规章条文
- 让 AI 基于附加文档回答并引用条目
- 通过 MCP 从外部客户端访问 1С 数据
- 分析日志注册中的错误记录

## 场景标签

`RAG` `聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L11: **ИИкона** — расширение для 1С:Предприятия. В чате можно сравнить договоры, найти пункт регламента или запросить да
> L37: Поддерживаются OpenAI-совместимые API, Anthropic, Google Gemini, GigaChat и YandexGPT. Для локальной модели можно и

## 星数曲线

```mermaid
xychart-beta
    title "andromanpro/1c-ai-connector 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 107 --> 112
    line [108, 109, 110, 109, 110, 111, 111]
```

2026-11-18 108 → 2026-12-17 111（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `df287c3aa64f` · [字段定义](../../DATASET.md)*
