# turantekin/Parrot

⭐ 144 · Swift · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/turantekin/Parrot) · [官网](https://openparrot.app) · 个人维护

**Mac 会议录音器：通话中实时 AI 助手与本地转录**

运行在 macOS（Apple Silicon）上的原生 SwiftUI 会议录音应用：录制并在本机转录所有通话，通话中根据用户自有文档给出建议回答，通话结束即生成报告。不加入会议机器人，可配合 Google Meet、Zoom、Teams 等任何 Mac 能听到的音频。转录、说话人分离与文档嵌入均在本机完成（Apple NaturalLanguage 框架 + BM25 索引、FluidAudio 13MB 说话人模型）。助手的模型可选 Claude（自带 key）、OpenAI 兼容服务器或 Ollama 本地模型。 GPL-3.0 开源，提供下载安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通话中基于本地文档（PDF/文本/Markdown）生成建议回答，标注出处文件
- 本机转录与说话人分离（FluidAudio 模型），无机器人加入会议
- 通话后自动生成带时间戳引用的报告、评分卡与教练建议
- 通过 MCP 连接 Claude Desktop/Claude Code/Codex/Cursor 读取会议记录

## 适用场景

- 销售/面试等通话中实时获取基于自家文档的回答
- 通话后自动生成会议报告与跟进邮件草稿
- 用 Claude Desktop 查询自己的历史会议记录
- 不希望通话音频上传到第三方服务的本地化记录

## 场景标签

`AI 助手` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L16: **A meeting recorder for your Mac with a live AI assistant built in. It records and transcribes every call on your 
> L18: No bot joins your meeting. It works with Google Meet, Zoom, Teams, or anything else your Mac can hear. Transcriptio
> L59: - Drop in PDFs, text or Markdown: pricing sheets, FAQs, playbooks. They're chunked and embedded **on your Mac** wit

## 星数曲线

```mermaid
xychart-beta
    title "turantekin/Parrot 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 132 --> 145
    line [133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 144]
```

2026-12-03 133 → 2027-01-02 144（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d9ff6a39cd19` · [字段定义](../../DATASET.md)*
