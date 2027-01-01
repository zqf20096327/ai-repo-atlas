# naxhq/NexQ

⭐ 258 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/naxhq/NexQ) · [官网](https://getnexq.com) · 组织维护

**Windows 端 AI 会议助手：实时转写双方通话并基于笔记作答**

基于 Tauri 2 的桌面应用，实时转写通话双方（麦克风与系统音频各一条流，各设引擎、语言与静音），按按键或 Auto-Answer 流式给出基于本地笔记、文件库的回答。3.0 引入按客户/课程/项目隔离的工作区、带来源引用的工作区聊天、发言要点跟随、记忆条目与本地 RAG（SQLite FTS 加嵌入）。支持 13 种语音转写引擎与 11 个 LLM 提供商，可完全离线运行，默认使用本地 Parakeet 模型；无机器人入会、无账号与用量上限。Windows 提供安装包，macOS/Linux 为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通话双方分轨转写，各自独立的引擎、语言与静音设置
- 11 个 LLM 提供商与 13 种 STT 引擎，可全离线（Parakeet/OPUS-MT 本地运行）
- 按工作区严格隔离的会议、文件库、记忆与聊天，回答带 [S1] 来源引用
- 本地 RAG 支持 PDF/DOCX/TXT/MD，文件夹由 file watcher 自动索引

## 适用场景

- 面试或网课中按键获取基于自己笔记的回答
- 为客户/项目分工作区管理会议记录与文档
- 无账号、离线环境下私密转写会议

## 场景标签

`知识库管理` `RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: **Free, open-source AI meeting assistant, with a workspace for every client, class and project.**
> L40: - **Two sides, one transcript.** Your mic ("You") and the call audio ("Them") are separate streams. Each has its ow
> L44: - **Bring your own models.** 13 speech-to-text engines and 11 LLM providers, including your existing Claude or Chat

## 星数曲线

```mermaid
xychart-beta
    title "naxhq/NexQ 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 167 --> 266
    line [175, 180, 184, 185, 187, 193, 203, 205, 208, 209, 213, 217, 218, 222, 225, 226, 228, 229, 232, 234, 241, 243, 245, 252, 254, 258]
```

2026-12-03 175 → 2027-01-01 258（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e1858f6c664a` · [字段定义](../../DATASET.md)*
