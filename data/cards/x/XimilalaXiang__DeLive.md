# XimilalaXiang/DeLive

⭐ 263 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/XimilalaXiang/DeLive) · [官网](https://delive.me) · 个人维护 · 中文 README

**系统音频实时转录与 AI 复核的本地优先桌面工作区**

Electron 桌面应用，捕获计算机正在播放的系统音频，经 14 个 ASR 后端（云端流式与本地 whisper.cpp、FunASR/SenseVoice）生成实时转录与悬浮双语字幕，也支持上传音视频文件离线转录。转录结果进入 AI Review Desk：AI 纠错、Markdown 聊天、问答线程、结构化简报与思维导图。会话数据本地存储，可选 S3/WebDAV 备份；提供本地 REST API、WebSocket 与 MCP server 供外部 AI 工具访问。Windows/macOS/Linux 提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个 ASR 后端，含本地 whisper.cpp 与 FunASR/SenseVoice 零 API 成本路径
- AI Review Desk：纠错 diff、多线程引用聊天、简报与思维导图
- 悬浮置顶字幕窗口，支持原文/译文/双语显示与说话人分离
- Open API、MCP server 与 Agent Skill，默认关闭、可选 Bearer 鉴权

## 适用场景

- 听网络课程或会议时实时出字幕并留档检索
- 会议结束后生成行动项、章节与思维导图
- 把本地音视频文件批量转录并导出 SRT/Markdown 等格式
- 通过 MCP 让外部 AI agent 读取会话数据

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L19: DeLive is a desktop transcription workspace for system audio. It captures whatever your computer is playing, routes
> L53: - **Fourteen ASR backends** — Soniox, Volcengine, Groq, SiliconFlow, Mistral AI, Deepgram, AssemblyAI, ElevenLabs, 
> L55: - **AI Review Desk** — transcript correction (Quick Fix / Review & Fix), structured briefings, multi-thread chat, Q

## 星数曲线

```mermaid
xychart-beta
    title "XimilalaXiang/DeLive 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 261 --> 265
    line [263, 264, 263, 262, 263, 263]
```

2026-11-27 263 → 2026-12-26 263（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `12c7cfce0b27` · [字段定义](../../DATASET.md)*
