# TsLu1s/talknexus

⭐ 65 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/TsLu1s/talknexus) · 个人维护

**基于 Ollama 的多模型聊天与 RAG 文档分析界面**

通过 Ollama API 接入多个语言模型（DeepSeek、Llama、Mistral 等 125+ 个）的聊天应用，基于 Streamlit 构建，使用 Poetry 管理依赖。提供模型管理界面（下载、切换模型）、带流式输出的实时聊天、会话历史管理，以及 RAG 文档分析功能：上传 PDF、选择嵌入模型与语言模型、自定义检索参数并保存实验配置以复现结果。需本地安装 Ollama 方可使用完整功能，在线演示版本无法调用 Ollama API。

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

- 通过 Ollama API 接入 DeepSeek、Llama、Mistral 等 125+ 模型
- RAG 文档分析：上传 PDF，支持多种嵌入模型与可自定义检索设置
- 模型管理界面：下载、监控安装进度与切换模型
- 实验管理：保存并复用文档分析配置以复现结果

## 适用场景

- 本地运行 Ollama 后在图形界面中与多个模型对话
- 上传 PDF 文档并针对内容提问
- 下载和管理本地语言模型
- 保存文档分析实验配置以便复现结果

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: A comprehensive and scalable Chatbot Application that integrates multiple language models through the Ollama API, fe
> L32: - Ollama API (latest version)

## 星数曲线

```mermaid
xychart-beta
    title "TsLu1s/talknexus 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 64 --> 66
    line [65, 65]
```

2026-11-25 65 → 2026-12-24 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9f397ada98ee` · [字段定义](../../DATASET.md)*
