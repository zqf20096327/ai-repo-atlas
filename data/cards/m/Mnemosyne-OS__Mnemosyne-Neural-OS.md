# Mnemosyne-OS/Mnemosyne-Neural-OS

⭐ 34 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Mnemosyne-OS/Mnemosyne-Neural-OS) · [官网](https://mnemosyne-os.io) · 组织维护

**本地优先的 AI 记忆管理桌面应用，供用户控制记忆进出**

Mnemosyne OS 是一个 Electron 桌面应用，在用户本机保存文档、笔记与 AI 对话组成的长期记忆（vault），并通过 MCP 让 Claude Code、Cursor、Codex 等智能体按授权读写这些记忆，回答附带来源。支持一键接入智能体、从 ChatGPT/Claude/Gemini 导出文件导入对话、MnemoHub 应用市场（40+ 应用与 Memory Packs）、本地模型（llama.cpp 上运行 LFM3、Whisper 语音识别、Piper/Qwen3-TTS 语音）、云服务按模型可选。界面为 AGPL-3.0，SDK/CLI 为 MIT，桌面应用内的记忆引擎闭源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：模型、嵌入、搜索、语音识别与语音合成都可完全在本地运行
- 通过 MCP 一键连接 Claude Code、Cursor、Antigravity，Claude Desktop 提供 .mcpb 文件
- Memory Packs 将公共知识（维基百科、法律文本、云厂商文档等）下载到本地 vault 并引用来源
- Memory Packs 将公共知识（维基百科、法律文本、云厂商文档等）下载到本地 vault 并引用来源

## 适用场景

- 让编码智能体跨会话读取项目文档与过往会话记忆
- 把 ChatGPT、Claude、Gemini 的导出对话汇总进一个本地可检索记忆
- 离线环境下用本地模型进行问答、听写与翻译

## 场景标签

`Agent 记忆` `知识库管理` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Mnemosyne OS is a desktop app that keeps a long-term memory of your documents,
> L119: Claude Code, Cursor, Codex or Antigravity connect to Mnemosyne OS over MCP.
> L94: run on your machine. Local models run on llama.cpp v1.1.0. The default model,

## 星数曲线

```mermaid
xychart-beta
    title "Mnemosyne-OS/Mnemosyne-Neural-OS 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 23 --> 40
    line [24, 25, 26, 28, 29, 39, 36, 31, 33, 34, 34]
```

2026-11-21 24 → 2026-12-20 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `58d884415324` · [字段定义](../../DATASET.md)*
