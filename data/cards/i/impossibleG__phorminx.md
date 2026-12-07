# impossibleG/phorminx

⭐ 116 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/impossibleG/phorminx) · [官网](phorminx.net) · 个人维护

**本地优先的 Windows 听写与会议转录笔记应用**

面向 Windows 10/11 的本地优先应用：按快捷键说话，语音在本机识别并插入当前应用；会议模式同时采集麦克风与电脑音频，逐行转录并可用本地模型添加翻译；另含 Investigations 卡片式研究笔记（本地 OCR 读截图）、Prompts 指令库、库内精确/本地语义搜索、通过 Tor 的点对点消息。格式化由本地 Ollama 模型执行，Ollama 可选，未配置时仅不启用 AI 格式化；另可经 Claude Code/Codex CLI 连接用户自己的 Claude 或 ChatGPT 账户。当前为 alpha 阶段，未 Authenticode 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音识别双模式：Vosk 快速、Whisper 准确（可选 Vulkan GPU）
- 本地 Ollama 多轮格式化，含词典纠正人名术语与按应用配置
- 会议双方音频转录+本地模型逐行翻译，会话可搜索
- 本地 OCR 截图识别与 Investigations 卡片时间线/图示视图

## 适用场景

- 在任意应用中按快捷键口述并自动插入整理后的文本
- 转录会议双方发言并生成对照翻译
- 把截图、链接、语音整理成可检索的研究笔记
- 在不上传录音的前提下留存与检索口述记录

## 场景标签

`语音识别` `OCR` `知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L36: Dictation: press Ctrl+Alt+Space, speak, the speech is recognized locally, optionally formatted by a local Ollama mo
> L70: Both sides of the call, transcribed and translated: your microphone and computer audio go to two local recognizers,
> L86: Everything about one question, in one place: pasted text, screenshots read by local OCR, links and voice notes beco

## 星数曲线

```mermaid
xychart-beta
    title "impossibleG/phorminx 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 107 --> 200
    line [193, 126, 118, 116, 115, 114, 115, 116, 116]
```

2026-11-07 193 → 2026-12-07 116（-77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6d949922190a` · [字段定义](../../DATASET.md)*
