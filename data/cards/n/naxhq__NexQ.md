# naxhq/NexQ

⭐ 226 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/naxhq/NexQ) · [官网](https://getnexq.com) · 组织维护

**给会议与面试者的本地优先 AI 助手：实时转写双方语音并基于笔记作答**

基于 Tauri 2 构建的桌面 AI 会议助手，将用户麦克风与通话系统音频作为两条独立流分别转写，各自可选语音引擎与语言。提问检测捕获问题后按键或自动作答，答案引用工作区内笔记、文档或录音时刻。按客户/课程/项目划分工作区，含文件库（本地 RAG 支持 PDF/DOCX/TXT/MD）、记忆、话术跟随等功能。支持 13 种语音转写引擎与 10 家 LLM 提供商，可全离线运行，也可使用已有 Claude/ChatGPT 订阅。Windows 提供安装包，macOS 与 Linux 为 beta。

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

- 麦克风与系统音频分双流转写，各自独立引擎、语言与静音
- 本地 RAG 文件库与带来源引用的工作区聊天（SQLite FTS + embeddings）
- 13 种 STT 引擎、10 家 LLM 提供商，可完全离线运行
- 提问检测支持 8 种语言，Auto-Answer 与一键作答

## 适用场景

- 面试时实时获得基于自己简历与笔记的回答建议
- 课堂或网课上做实时转写与讲座助手
- 为客户分别管理工作区内的会议、文件与记忆
- 会后将录音与转写对照回放并生成摘要与行动项

## 场景标签

`AI 助手` `语音识别` `RAG` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L8: It transcribes both sides of a call live and answers from your own notes, with local models or the AI you already us
> L42: - **Bring your own models.** 13 speech-to-text engines and 10 LLM providers, including your existing Claude or Chat
> L92: 2. **Pick an LLM** in Settings → LLM Providers. Ollama is found automatically, cloud providers need a key, and Clau

## 星数曲线

```mermaid
xychart-beta
    title "naxhq/NexQ 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 132 --> 233
    line [140, 143, 146, 150, 153, 163, 164, 167, 168, 170, 175, 180, 184, 185, 187, 193, 203, 205, 208, 209, 213, 217, 218, 222, 225]
```

2026-11-20 140 → 2026-12-19 225（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f9ff337f64ae` · [字段定义](../../DATASET.md)*
