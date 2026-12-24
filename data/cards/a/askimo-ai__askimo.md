# askimo-ai/askimo

⭐ 669 · Kotlin · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/askimo-ai/askimo) · [官网](https://askimo.chat) · 组织维护 · 中文 README

**本地优先的多模型 AI 桌面客户端：聊天、RAG、技能与 Agent**

Compose Multiplatform 构建的桌面应用，聚合多家 LLM 提供商（含 OpenAI 兼容端点与本地 Ollama/LM Studio），提供聊天、本地 RAG（BM25+向量混合检索）、MCP 工具接入、YAML/自然语言定义的多步 Plans 工作流、聊天内脚本执行与跨 agent CLI 的可复用 Skills。数据（RAG 索引、会话、用量统计）全部存于本地 SQLite。面向希望在单应用内使用多模型并保持数据不出本机的桌面用户。macOS/Windows/Linux 提供下载包；源码构建需 JDK 25+。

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

- 多提供商接入：内置 OpenAI/Claude/Gemini/Grok/Ollama，兼容任意 OpenAI 端点
- 本地 RAG（BM25+向量混合检索），数据不出本机
- 委托 Claude Code/Codex/Antigravity/Copilot CLI 等 agent 并流式展示工具调用
- 本地离线语音：whisper.cpp 语音输入与 Piper 语音输出

## 适用场景

- 在单一桌面应用中切换使用多家模型聊天
- 对本地文件夹和网页建立索引并问答（RAG）
- 用表单编排多步 AI 工作流并导出 PDF/Word
- 从同一界面调度多个编码 agent CLI 执行任务

## 场景标签

`工作流自动化` `编码 Agent` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L1: Askimo - AI toolkit for your workflows.
> L5:  Chat · Search your files and the web · Run scripts · Build multi-step AI workflows · Execute AI agent skills - all 
> L41: - **One app, every model.** Stop juggling browser tabs. Chat with OpenAI, Claude, Gemini, Grok, a local Ollama mode

## 星数曲线

```mermaid
xychart-beta
    title "askimo-ai/askimo 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 554 --> 679
    line [564, 576, 581, 586, 592, 593, 599, 604, 610, 615, 619, 620, 621, 622, 628, 633, 639, 644, 648, 650, 654, 657, 659, 662, 664, 667, 669]
```

2026-11-25 564 → 2026-12-24 669（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `70e01bb214af` · [字段定义](../../DATASET.md)*
