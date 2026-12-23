# AgentXZY/Aether

⭐ 10 · Java · 推送 2026-06-24 · [GitHub](https://github.com/AgentXZY/Aether) · 个人维护

**桌面本地 AI 助手应用：本地 Ollama 优先、云回落保隐私**

基于 Java 21 + Spring Boot 3.3 构建的桌面 AI 助手（首个内置助手名为 Alfred），定位为本地优先、注重隐私的智能工作台。当前功能包括本地 LLM 聊天界面、PDF 上传与 RAG 处理（文本提取、分块、存储）、本地与云端 LLM 之间的路由回落、基于 SQLite 的会话记忆，以及供聊天和文档操作调用的 REST API。计划中的方向包括 Tauri 桌面 UI、向量数据库、语音输入输出与 Agent 框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Ollama 优先、Google Gemini 云端回落的 Provider 路由
- PDF 上传、文本提取、分块与存储的 RAG 流程（PDFBox）
- 基于 SQLite 的会话记忆与长期上下文
- 提供聊天与文档操作的 REST API

## 适用场景

- 在本地离线环境下与个人文档进行问答
- 搭建隐私优先的个人桌面 AI 助手
- 通过 REST API 将文档问答能力接入其他工具

## 场景标签

`AI 助手` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L9: Aether aims to transform your computer into a **smart, private, and autonomous workspace**. It combines local AI pow
> L21: - **Chat Interface** with local LLM support (Ollama)
> L23: - **AI Provider Router** (Local vs Cloud fallback)

## 星数曲线

```mermaid
xychart-beta
    title "AgentXZY/Aether 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1d1c625be4a2` · [字段定义](../../DATASET.md)*
