# naxhq/NexQ

⭐ 217 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/naxhq/NexQ) · [官网](https://getnexq.com) · 组织维护

**本地优先的实时会议转写与基于个人笔记的 AI 应答助手**

基于 Tauri 2 的桌面应用，将麦克风（You）与系统音频（Them）分成两路流分别转写，支持 13 种语音识别引擎与 10 家 LLM 提供方，可全离线运行或使用现有 Claude/ChatGPT 订阅。3.0 引入按客户/课程/项目划分的 workspace，隔离会议、文件、笔记与记忆；会议中按键或自动应答，答案基于 Library 中的笔记、幻灯片等文件并带来源引用；本地 RAG 覆盖 PDF/DOCX/TXT/MD。Windows 提供安装包，macOS 与 Linux 为 beta。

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

- 双声道分离转写：双方各自独立的引擎、语言与静音控制
- 13 种 STT 引擎、10 家 LLM 提供方、5 家翻译提供方可选，支持全离线运行
- workspace 隔离的会议/文件/记忆管理，答案带来源引用并可跳转到原时刻
- 本地 RAG（SQLite FTS + embeddings）与文件索引文件监视器

## 适用场景

- 面试时实时获得基于自己简历和笔记的回答要点
- 客户会议按工作区隔离管理会议记录、文件与记忆
- 上课或听讲座时做实时笔记并获得讲座助手支持
- 无网络环境下用本地模型完成会议转写与问答

## 场景标签

`语音识别` `RAG` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: **Free, open-source AI meeting assistant, with a workspace for every client, class and project.**
> L8: It transcribes both sides of a call live and answers from your own notes, with local models or the AI you already us
> L42: - **Bring your own models.** 13 speech-to-text engines and 10 LLM providers, including your existing Claude or Chat

## 星数曲线

```mermaid
xychart-beta
    title "naxhq/NexQ 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 122 --> 225
    line [130, 132, 133, 140, 143, 146, 150, 153, 163, 164, 167, 168, 170, 175, 180, 184, 185, 187, 193, 203, 205, 208, 209, 213, 217]
```

2026-11-17 130 → 2026-12-16 217（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `57edc7a74a16` · [字段定义](../../DATASET.md)*
