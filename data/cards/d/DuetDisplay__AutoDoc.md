# DuetDisplay/AutoDoc

⭐ 85 · TypeScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/DuetDisplay/AutoDoc) · [官网](https://getautodoc.com/) · 组织维护 · 中文 README

**macOS/Windows 本地运行的会议记录应用：转录、笔记与时间戳回放**

AutoDoc 是一款开源、本地优先的会议笔记应用，录制屏幕与会议音频，生成可编辑笔记，点击笔记时间戳可回放对应时刻。转录、笔记生成与跨会议 Ask AI 均在本机运行，无需账号或 API key。转录基于 MLX（macOS）或 Parakeet（Windows），笔记通过其托管的本地 Ollama 实例生成。支持多轨道录制、27 种会议语言、AES-256-GCM 加密存储、日历自动录制与全文检索。Apple Silicon 与 Windows x64 提供安装包，低配机器仅支持英文并使用更小的笔记模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕、麦克风、系统音频多轨录制，点击时间戳回放对应时刻
- 本机转录与笔记生成，经 AutoDoc 托管的本地 Ollama 实例运行
- 检测 Zoom/Meet/Teams/Webex/Slack 会议并可按日历事件自动录制
- AES-256-GCM 加密存储录音、转录与笔记，导出 PDF/Word/Markdown

## 适用场景

- 会议后获得可编辑的总结笔记并回放关键片段
- 在离线或不出网的设备上处理会议录音
- 跨多场会议用 Ask AI 检索并提问

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: AutoDoc is an open-source, local-first meeting notes app for macOS and Windows. Record your screen and meeting audio
> L22: - **Local notes, no accounts.** Notes run through a local Ollama instance AutoDoc manages. No AutoDoc account, no A
> L137: AutoDoc is a single Electron app. The **main process** owns recording, the transcription and summarization pipelin

## 星数曲线

```mermaid
xychart-beta
    title "DuetDisplay/AutoDoc 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 72 --> 86
    line [73, 74, 76, 77, 78, 80, 81, 82, 83, 84, 85, 85]
```

2026-11-18 73 → 2026-12-17 85（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `53258896ee7b` · [字段定义](../../DATASET.md)*
