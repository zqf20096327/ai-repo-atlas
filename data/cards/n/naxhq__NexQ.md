# naxhq/NexQ

⭐ 187 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/naxhq/NexQ) · [官网](https://getnexq.com) · 组织维护

**本地优先的 AI 会议助手：实时转写双方通话并基于笔记作答**

基于 Tauri 2 的桌面 AI 会议助手，Windows 与 macOS 提供安装包。捕获麦克风与系统音频双流，分别以独立的语音引擎实时转写；在通话中按键或开启 Auto-Answer 后基于笔记、文档生成流式回答。3.0 引入工作区隔离、跨会议带引用的聊天、Talking points、记忆与本地 RAG（SQLite FTS + embeddings）。支持 13 种语音转写引擎与 10 个 LLM 提供商，可完全离线运行，MIT 许可，无账号与用量上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 双声道分离转写：麦克风与系统音频各自独立引擎、语言与静音
- 13 种 STT 引擎、10 个 LLM 提供商，含 Ollama 自动发现与 Claude/ChatGPT 订阅直用
- 工作区隔离与本地 RAG，回答带 [S1] 引用并可回跳到会议时刻
- 免账号、无遥测，密钥存 OS 凭据库，数据本地化

## 适用场景

- 远程会议或面试时实时获得基于自己笔记的回答
- 按客户/课程/项目分工作区管理会议、文件与记忆
- 离线环境下本地转写与本地模型作答，数据不出机
- 通话录音导入后重新生成带说话人标签的转写

## 场景标签

`语音识别` `RAG` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: **Free, open-source AI meeting assistant, with a workspace for every client, class and project.**
> L39: - **Answers in the moment.** Questions are caught as they are asked. Press one key, or turn on Auto-Answer, and the
> L42: - **Bring your own models.** 13 speech-to-text engines and 10 LLM providers, including your existing Claude or Chat

## 星数曲线

```mermaid
xychart-beta
    title "naxhq/NexQ 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 61 --> 198
    line [72, 115, 120, 124, 123, 126, 129, 130, 132, 133, 140, 143, 146, 150, 153, 163, 164, 167, 168, 170, 175, 180, 184, 185, 187]
```

2026-11-07 72 → 2026-12-07 187（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b39d6b6ee688` · [字段定义](../../DATASET.md)*
