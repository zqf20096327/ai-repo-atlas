# askimo-ai/askimo

⭐ 657 · Kotlin · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/askimo-ai/askimo) · [官网](https://askimo.chat) · 组织维护

**本地优先的多模型 AI 桌面聊天与工作流客户端**

基于 Compose Multiplatform 的桌面 AI 工具：统一接入 OpenAI、Claude、Gemini、Grok、Ollama 及任意 OpenAI 兼容端点；提供本地 RAG（BM25+向量检索）、MCP 工具连接、表单式多步 Plans 工作流、Python/Bash/JS 脚本执行、以及调用 Claude Code/Codex/Antigravity 等 agent CLI 与跨 agent 复用 Skills。数据本地存储于 SQLite，支持离线语音识别与合成。提供 macOS/Windows/Linux 安装包，源码构建需 JDK 25+。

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

- 多模型接入：内置多家服务商模板并支持任意 OpenAI 兼容端点自定义 base URL
- 本地 RAG：混合 BM25+向量检索，数据不出本机
- MCP 工具集成（stdio/HTTP）与 YAML 定义的多步 Plans 工作流
- 本地 Whisper（whisper.cpp）语音识别与 Piper 语音合成

## 适用场景

- 在一个桌面应用里切换使用多个云端或本地模型聊天
- 对本地文件夹建索引后用自然语言检索和问答
- 把目标委托给 Claude Code 等编码 agent 并流式查看执行过程
- 用表单串联多步 AI 流水线并导出为 PDF/Word

## 场景标签

`RAG` `工作流自动化` `语音识别` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Chat · Search your files and the web · Run scripts · Build multi-step AI workflows · Execute AI agent skills - all 
> L41: - **One app, every model.** Stop juggling browser tabs. Chat with OpenAI, Claude, Gemini, Grok, a local Ollama mode

## 星数曲线

```mermaid
xychart-beta
    title "askimo-ai/askimo 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 541 --> 667
    line [551, 552, 559, 564, 576, 581, 586, 592, 593, 599, 604, 610, 615, 619, 620, 621, 622, 628, 633, 639, 644, 648, 650, 654, 657]
```

2026-11-20 551 → 2026-12-19 657（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `1e120b906e9d` · [字段定义](../../DATASET.md)*
