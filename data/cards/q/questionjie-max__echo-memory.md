# questionjie-max/echo-memory

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/questionjie-max/echo-memory) · [官网](https://github.com/questionjie-max/echo-memory/releases/latest) · 个人维护 · 中文 README

**macOS 本地优先的个人记忆系统：把录音与文档变成可溯源记忆**

基于 Tauri（React 前端 + Rust 后端）的 macOS 应用，将麦克风/系统音频、导入的音频与文档、AI 对话导出（ChatGPT/Claude）统一进入本地 SQLite 库；用 SenseVoice 或 Whisper 本地转录，默认用本地 Ollama 分析，生成带时间戳的摘要、决策与行动项；通过全文+向量检索返回逐字核对过的引用，并经只读 MCP 服务器向授权 AI 工具暴露已确认的记忆。三方处理默认关闭，凭据存于 macOS Keychain。仅支持 macOS Apple Silicon、单设备单用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 手机/录音笔/相机音频与文档、AI 对话导出统一入本地库
- SenseVoice/Whisper 本地转录，分块断点续转
- 引用逐字与原文核对，不符不展示
- 只读 MCP 服务器（默认关闭，stdio 本地运行）向 agent 提供记忆

## 适用场景

- 把会议和访谈录音沉淀为可检索、可引用的笔记与知识库
- 让本地 AI 工具通过 MCP 读取我的项目上下文和行动项
- 追踪自己对某一话题的看法如何随证据变化

## 场景标签

`知识库管理` `语音识别` `向量数据库` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L31: - **Understand**: transcribe locally with SenseVoice for Chinese or Whisper for multilingual audio, and analyze wit
> L34: - **Retrieve with evidence**: search across recordings, documents, and confirmed memories with full-text and vector
> L36: - **Let agents use it**: a local, read-only MCP server gives authorized AI tools access to records, project context

## 星数曲线

```mermaid
xychart-beta
    title "questionjie-max/echo-memory 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-26", "2026-12-27"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-28 25 → 2026-12-27 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0b65568236e6` · [字段定义](../../DATASET.md)*
