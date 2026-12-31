# askimo-ai/askimo

⭐ 672 · Kotlin · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/askimo-ai/askimo) · [官网](https://askimo.chat) · 组织维护 · 中文 README

**本地优先的 AI 桌面应用：多模型聊天、RAG、Skills 与 Agent**

面向桌面用户的 AI 工具箱，提供多模型聊天、本地文件与网页检索（RAG）、多步骤工作流（Plans）、脚本执行、MCP 工具接入及语音输入/朗读。数据（RAG 索引、会话历史、用量统计）保存在本地 SQLite，支持多 provider 切换与自定义 OpenAI 兼容端点。提供 macOS/Windows/Linux 安装包，源码构建需 JDK 25+，基于 Kotlin/Compose Multiplatform。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 接入：OpenAI、Claude、Gemini、Grok、Ollama 及任意 OpenAI 兼容端点
- 本地 RAG：BM25 + 向量混合检索，含检索跳过分类器
- MCP 工具集成（stdio/HTTP）与可复用 Skills
- 本地离线语音：whisper.cpp 转写与 Piper 朗读

## 适用场景

- 在一个桌面应用里切换使用多个 AI 模型聊天
- 对本地文件做检索问答（RAG）
- 编排多步骤 AI 工作流并导出为 PDF/Word/Markdown
- 调用本地 MCP 服务器工具或委派目标给 agent CLI

## 场景标签

`AI 助手` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Chat · Search your files and the web · Run scripts · Build multi-step AI workflows · Execute AI agent skills - all 
> L41: - **One app, every model.** Stop juggling browser tabs. Chat with OpenAI, Claude, Gemini, Grok, a local Ollama mode
> L48: > 🔒 **Privacy by design.** Your files, RAG index, conversation history, and telemetry all stay on your machine, not

## 星数曲线

```mermaid
xychart-beta
    title "askimo-ai/askimo 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 592 --> 679
    line [599, 604, 610, 615, 619, 620, 621, 622, 628, 633, 639, 644, 648, 650, 654, 657, 659, 662, 664, 667, 669, 671, 672, 671, 672, 672]
```

2026-12-02 599 → 2026-12-31 672（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e74c8e10acb0` · [字段定义](../../DATASET.md)*
