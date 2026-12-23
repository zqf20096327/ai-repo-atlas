# Sczitzo/Draftr

⭐ 4 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Sczitzo/Draftr) · [官网](https://sczitzo.github.io/Draftr/) · 个人维护

**给 Windows/Mac 用户的离线语音听写与会议记录应用**

纯 Rust 桌面应用，支持 64 位 Windows 10/11 与 Apple Silicon macOS 14.2+：按住热键即语音输入并粘贴文本、转录音频文件、本地录制会议（无需会议机器人加入），并通过本地 MCP 或内置 CLI 让 Claude Desktop、Cursor 等 AI 工具直接查询会议记录、笔记与任务。语音识别离线运行：Windows 捆绑 Parakeet 0.6B（CPU，中位延迟 363 ms），Mac 使用 Metal 加速 Whisper 或 Apple SpeechAnalyzer。可选内置本地 GPU 模型做文本清理，不支持 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住热键在任意应用中语音输入并粘贴清洁文本（保留剪贴板）
- 本地录制 Zoom/Teams/Meet 音频，无需 Notetaker Bot 加入会议
- 本地 MCP 与 CLI 使 AI 工具无需复制粘贴即可查询会议、笔记与任务
- Windows 捆绑离线 Parakeet 0.6B 语音模型（~458–486 MiB 内存，0 MB GPU）

## 适用场景

- 在任意应用中用语音代替键盘输入草稿
- 开会时不邀请机器人，本地记录并整理发言与任务
- 让 Claude Desktop/Cursor 直接检索历史会议记录和待办
- 转录本地音频文件并清理口头填充词

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Draftr is a free, open-source app for 64-bit Windows 10/11 and Apple Silicon macOS (14.2+). Hold a key to type with 
> L46: - **CPU & RAM (offline English dictation):** 64-bit Windows 10 or 11 (x64) or **Apple Silicon macOS 14.2 Sonoma+** 
> L37: |**Consult your AI about meetings & notes with zero copy-pasting**|Record a call and jot notes in **Live Notepad** 

## 星数曲线

```mermaid
xychart-beta
    title "Sczitzo/Draftr 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5e3ae626c9f6` · [字段定义](../../DATASET.md)*
