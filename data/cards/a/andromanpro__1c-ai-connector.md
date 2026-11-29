# andromanpro/1c-ai-connector

⭐ 109 · 1C Enterprise · MIT · 推送 2026-11-27 · [GitHub](https://github.com/andromanpro/1c-ai-connector) · [官网](https://androman.pro) · 个人维护

**为 1С:Предприятие 8.3 提供 LLM 接入的扩展连接器**

以 1C 扩展（.cfe）形式安装到 1С:Предприятие 8.3 的 AI 连接器，提供带历史与附件的专家聊天、模型调用 1C 数据的工具（function calling 代理循环）、基于内置检索或 Qdrant 的知识库 RAG、通过 HTTP 暴露 1C 工具的 MCP 服务器、错误日志采集与 AI 分析及 Telegram 通知，以及按文本描述生成 Mermaid/PlantUML/GraphViz/BPMN 图。API 密钥存放于 БСП 安全存储，发送前提供个人数据替换控制。经 1C 8.3.27.1989 与 БСП 3.1.11.466 验证，含 1178 项 EDT 测试。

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

- 代理循环工具调用：模型可查询元数据并读取所选数据库中用户可访问的数据
- RAG 知识库检索，内置检索或 Qdrant 向量库
- MCP 服务器：外部 AI 代理经 HTTP 调用 1C 工具
- 错误监控日志采集与 AI 分析、Telegram 通知

## 适用场景

- 在 1C 中直接与 LLM 对话并查询业务数据
- 用 AI 分析 1C 错误日志并推送 Telegram 通知
- 让外部 AI 代理通过 MCP 访问 1C 系统工具
- 由文本描述生成流程图与 BPMN 图

## 场景标签

`RAG` `聊天机器人` `代码生成` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L3: Расширение для работы с языковыми моделями прямо из 1С. Чат с экспертами,
> L33: Поддерживаются OpenAI-совместимые API, Anthropic, Google Gemini, YandexGPT и GigaChat.

## 星数曲线

```mermaid
xychart-beta
    title "andromanpro/1c-ai-connector 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 105 --> 111
    line [106, 107, 106, 108, 109, 110, 109, 109]
```

2026-10-27 106 → 2026-11-29 109（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `03f7d280b4d3` · [字段定义](../../DATASET.md)*
