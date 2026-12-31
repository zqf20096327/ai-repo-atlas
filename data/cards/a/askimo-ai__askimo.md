# askimo-ai/askimo

⭐ 672 · Kotlin · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/askimo-ai/askimo) · [官网](https://askimo.chat) · 组织维护

**本地优先的多模型 AI 桌面客户端：聊天、RAG、MCP 工具与 Agent**

跨平台桌面应用（Kotlin/Compose Multiplatform 构建），整合多模型聊天、本地文件与网页 RAG、多步 AI 工作流（Plans）、脚本执行、MCP 工具接入，并可调度 Claude Code、Codex 等自主编码 Agent CLI 与可复用 Skills。内置 Whisper/Piper 离线语音输入输出，会话与 RAG 索引存储于本地 SQLite。需自行配置 API key 或本地模型端点；AGPLv3 许可，支持 macOS/Windows/Linux 安装包及源码构建。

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

- 多 Provider 聊天：OpenAI/Claude/Gemini/Grok/Ollama 内置，兼容任意 OpenAI-compatible 端点
- 本地 RAG：BM25 + 向量混合检索，数据不出本机
- MCP 工具接入与多步 Plans 工作流（YAML 或自然语言定义）
- 调度 Claude Code/Codex/Copilot CLI 等 Agent，Skills 跨 Agent 复用

## 适用场景

- 在同一桌面应用中切换多家模型聊天，避免浏览器多标签切换
- 对本地文件和文件夹建索引并问答检索
- 通过表单串联多步 AI 流水线并导出 PDF/Word
- 在聊天中调用 MCP 服务器工具或委派编码 Agent 任务

## 场景标签

`RAG` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Askimo - AI toolkit for your workflows.
> L41: - **One app, every model.** Stop juggling browser tabs. Chat with OpenAI, Claude, Gemini, Grok, a local Ollama mode
> L94: - **Local RAG** - Index local folders, files, and web URLs. Hybrid BM25 + vector retrieval with an AI classifier th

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `378b54825ab2` · [字段定义](../../DATASET.md)*
