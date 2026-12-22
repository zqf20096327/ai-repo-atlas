# naxhq/NexQ

⭐ 229 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/naxhq/NexQ) · [官网](https://getnexq.com) · 组织维护

**开源 AI 会议助手：实时转写通话双方并基于你的笔记作答**

基于 Tauri 2 的桌面应用（MIT 许可，无账号、无用量上限），在通话中分别采集麦克风与系统音频，为两侧提供独立的语音引擎、语言与静音设置，实时生成带说话人标签的转写；提问被检测到后可一键或自动流式生成基于用户笔记、幻灯片等文件的回答。3.0 引入工作区：按客户/课程/项目隔离会议、文件、记忆与谈话要点，工作区聊天带来源引用。支持 13 种语音转写引擎与 11 家 LLM 提供商，可完全离线运行，也可使用已有的 Claude 或 ChatGPT 订阅。Windows 提供安装包，macOS 与 Linux 为 beta。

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

- 麦克风与系统音频双流分别转写，各侧独立引擎与语言
- 13 种语音转写引擎、11 家 LLM 提供商，支持全本地离线运行
- 工作区隔离 + 本地 RAG（SQLite FTS + embeddings，支持 PDF/DOCX/TXT/MD）
- 回答带来源引用，可回跳到会议对应时刻

## 适用场景

- 面试、课堂、口头考试练习中实时获得基于自己笔记的回答
- 为客户或项目建立独立工作区管理会议记录与资料
- 会后搜索、总结并导出带说话人标签的转写记录
- 离线环境下对通话进行实时转写与翻译

## 场景标签

`语音识别` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L8: It transcribes both sides of a call live and answers from your own notes, with local models or the AI you already us
> L42: - **Bring your own models.** 13 speech-to-text engines and 11 LLM providers, including your existing Claude or Chat
> L133: - 13 speech-to-text engines, 11 LLM providers and 5 translation providers. Run everything on your PC, or use your 

## 星数曲线

```mermaid
xychart-beta
    title "naxhq/NexQ 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 138 --> 237
    line [146, 150, 153, 163, 164, 167, 168, 170, 175, 180, 184, 185, 187, 193, 203, 205, 208, 209, 213, 217, 218, 222, 225, 226, 228, 229]
```

2026-11-23 146 → 2026-12-22 229（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `c80ce4440da2` · [字段定义](../../DATASET.md)*
