# askimo-ai/askimo

⭐ 622 · Kotlin · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/askimo-ai/askimo) · [官网](https://askimo.chat) · 组织维护 · 中文 README

**本地优先的多模型 AI 桌面客户端：聊天、RAG、MCP 与 agent**

基于 Compose Multiplatform 的原生桌面应用（macOS/Windows/Linux 安装包），支持聊天、本地 RAG（BM25+向量混合检索）、YAML 定义的多步 Plans 工作流、脚本执行、MCP 工具接入，以及向 Claude Code/Codex/Antigravity 等 agent CLI 委派任务。文件、RAG 索引、会话历史与用量统计均存于本地 SQLite。语音功能支持本地 whisper.cpp 转写与 Piper 朗读。源码构建需 JDK 25+ 与 Git。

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

- 多模型接入：内置 OpenAI/Claude/Gemini/Grok/Ollama 模板及任意 OpenAI 兼容端点
- 本地 RAG：混合 BM25+向量检索，数据不出本机
- MCP 工具集成与跨 agent 复用的 Skills 定义
- 本地离线语音转写（whisper.cpp）与朗读（Piper）

## 适用场景

- 在同一桌面客户端中切换多家模型聊天
- 对本地文件与网页做索引并问答检索
- 把目标委派给已安装的编码 agent CLI 并流式查看过程
- 通过表单界面串联多步 AI 工作流并导出文档

## 场景标签

`AI 助手` `RAG` `编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Askimo - AI toolkit for your workflows.
> L5:  Chat · Search your files and the web · Run scripts · Build multi-step AI workflows · Execute AI agent skills - all 
> L89: - **Multi-provider** - OpenAI, Claude, Gemini, Grok, and Ollama built in, plus one-click templates for OpenRouter, 

## 星数曲线

```mermaid
xychart-beta
    title "askimo-ai/askimo 星数(近 21 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 534 --> 630
    line [542, 543, 548, 549, 551, 552, 559, 564, 576, 581, 586, 592, 593, 599, 604, 610, 615, 619, 620, 621, 622]
```

2026-11-11 542 → 2026-12-10 622（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `934fb4e59046` · [字段定义](../../DATASET.md)*
