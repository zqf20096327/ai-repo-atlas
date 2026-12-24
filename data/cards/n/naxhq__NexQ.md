# naxhq/NexQ

⭐ 234 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/naxhq/NexQ) · [官网](https://getnexq.com) · 组织维护

**面向会议/面试场景的本地优先 AI 会议助手：实时转写双方通话并基于笔记作答**

基于 Tauri 2 构建的桌面会议助手，Windows 提供正式版，macOS（Apple Silicon）与 Linux 为 beta。分别捕获麦克风与系统音频两条流，实时转写通话双方并按各自语言/引擎处理；检测提问后一键或自动生成为基于本地笔记、幻灯片等文件的回答。3.0 引入按客户/课程/项目隔离的工作区，含工作区聊天（带来源引用）、要点跟随、记忆与本地 RAG 库（SQLite FTS + embeddings，支持 PDF/DOCX/TXT/MD）。提供安装包与源码构建，自动签名更新。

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

- 双方分离转写：麦克风与系统音频各自独立引擎、语言与静音
- 13 个语音转写引擎、11 个 LLM 提供方、5 个翻译提供方，可全离线运行
- 工作区隔离与本地 RAG（SQLite FTS + embeddings），回答带 [S1] 来源引用
- 问题检测支持 8 种语言的 Auto-Answer，覆盖面试、讲座、口试等场景

## 适用场景

- 面试/口试练习时实时获取基于自己笔记的提示
- 为每个客户或课程建立隔离的会议、文件与记忆工作区
- 会后检索历史会议并导出 Markdown 笔记与摘要
- 隐私敏感场景下用本地模型全程离线转写通话

## 场景标签

`知识库管理` `RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L8: It transcribes both sides of a call live and answers from your own notes, with local models or the AI you already us
> L44: - **Bring your own models.** 13 speech-to-text engines and 11 LLM providers, including your existing Claude or Chat
> L122: - **A Library** of documents, notes, folders and tools. Folders are indexed and kept up to date by a file watcher.

## 星数曲线

```mermaid
xychart-beta
    title "naxhq/NexQ 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 142 --> 242
    line [150, 153, 163, 164, 167, 168, 170, 175, 180, 184, 185, 187, 193, 203, 205, 208, 209, 213, 217, 218, 222, 225, 226, 228, 229, 232, 234]
```

2026-11-25 150 → 2026-12-24 234（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9fb469c1417b` · [字段定义](../../DATASET.md)*
