# OpenWhispr/openwhispr

⭐ 13,959 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/OpenWhispr/openwhispr) · [官网](https://openwhispr.com) · 组织维护

**跨平台隐私优先语音转文字听写桌面应用，支持本地与云端模型**

OpenWhispr 是一款 macOS/Windows/Linux 桌面语音转文字应用：按全局热键说话后文字粘贴到光标处，音频可完全留在本地处理。核心机制是本地/云端双路径：本地支持 Ribbon 1、Whisper、Parakeet、Cohere Transcribe 等语音模型及说话人分离，云端则提供托管转写（含免费额度与付费计划）。另有语音助手、会议转写、笔记语义搜索、公开 API 与 MCP 服务器。源码以 MIT 许可发布，需 Node.js 24+ 从源码运行开发版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线转写（Ribbon 1、Whisper、Parakeet、Cohere、Orukeet），音频不出设备
- 全局热键听写并自动粘贴，另设翻译听写热键
- 会议自动检测与本地说话人分离（声纹识别）
- 提供公开 API 与 MCP 服务器管理笔记与转写

## 适用场景

- 在任意应用中用快捷键语音输入文字
- 对 Zoom/Teams/FaceTime 会议做本地转写与说话人标注
- 用语音向 AI 助手下指令并就地编辑选中文本

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12:  Privacy-first voice-to-text dictation with AI agents, meeting transcription, and notes. Cross-platform for macOS, 
> L20: OpenWhispr turns your voice into text, notes, and actions from your desktop. Press a hotkey, speak, and your words 
> L50: - **Local or cloud — your choice** — all core features (transcription, AI reasoning, speaker diarization, semantic 

## 星数曲线

```mermaid
xychart-beta
    title "OpenWhispr/openwhispr 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 11840 --> 14151
    line [12032, 12116, 12215, 12273, 12328, 12364, 12415, 12474, 12539, 12592, 12639, 12683, 12709, 12756, 12943, 13036, 13130, 13220, 13316, 13438, 13504, 13615, 13683, 13739, 13818, 13893, 13959]
```

2026-11-24 12,032 → 2026-12-23 13,959（+1,927）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `47201f774a82` · [字段定义](../../DATASET.md)*
