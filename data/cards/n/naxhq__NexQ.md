# naxhq/NexQ

⭐ 187 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/naxhq/NexQ) · [官网](https://getnexq.com) · 组织维护

**本地优先的 AI 会议助手：实时转录双方通话并基于笔记作答**

基于 Tauri 2 的桌面应用，将麦克风（You）与系统音频（Them）作为两路独立流分别转录，各自可选语音引擎与语言。会议中通过按键或 Auto-Answer 基于工作区笔记、文档生成回答；3.0 引入工作区隔离、带来源引用的工作区聊天、Talking points、Memory 与本地 RAG（SQLite FTS 加嵌入，支持 PDF/DOCX/TXT/MD）。支持 13 个 STT 引擎、10 个 LLM 提供商与 5 个翻译提供商，可完全离线运行。Windows 提供安装包，macOS（Apple Silicon）与 Linux 为 beta。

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

- 双方分离转录：每侧独立语音引擎、语言与静音，含说话人标注
- 13 个 STT 引擎、10 个 LLM 提供商，可订阅使用 Claude/ChatGPT 无需 API key
- 工作区隔离 + 本地 RAG 文件索引 + 带来源引用的回答
- 无 bot 加入通话、无账号、无遥测，MIT 许可可完全离线

## 适用场景

- 面试或课程中实时获取基于自己笔记的回答提示
- 按客户/项目隔离管理会议记录、文件与记忆
- 离线环境下在本地完成会议转录与问答

## 场景标签

`知识库管理` `RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: **Free, open-source AI meeting assistant, with a workspace for every client, class and project.**
> L38: - **Two sides, one transcript.** Your mic ("You") and the call audio ("Them") are separate streams. Each has its ow
> L133: - 13 speech-to-text engines, 10 LLM providers and 5 translation providers. Run everything on your PC, or use your 

## 星数曲线

```mermaid
xychart-beta
    title "naxhq/NexQ 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 108 --> 194
    line [115, 120, 124, 123, 126, 129, 130, 132, 133, 140, 143, 146, 150, 153, 163, 164, 167, 168, 170, 175, 180, 184, 185, 187, 187]
```

2026-11-08 115 → 2026-12-08 187（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `5264a8f22ebb` · [字段定义](../../DATASET.md)*
