# starixs/StarDive

⭐ 1,521 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://stardive.ai) · 组织维护 · 中文 README

**开源语音桌面 Agent：语音/文本控制屏幕，macOS 与 Windows**

跨平台桌面语音 Agent，用户以英文或普通话语音/文本指令控制屏幕：后台模式通过 macOS AX 与 Windows UIA 执行操作而不占用光标，Drive 模式经许可后进行真实鼠标键盘输入，双击 Esc 随时停止。支持单屏隔离共享、任务历史审计、Agent Island 浮层与 A2UI 微件。模型接入方式包括 BYOK 云端 API、本地 Ollama/vLLM 端点与设备端 ASR（Qwen3-ASR/SenseVoice/Whisper）；官方安装版需 Raixis 账号并内置豆包实时语音，源码构建无登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Background/Drive 双模式：后台 AX/UIA 控制不劫持光标，Drive 需显式授权真实输入
- 本地低延迟感知：macOS Swift Metal 32×32、Windows D3D11 30fps FastBrain
- 多模型接入：BYOK 云端 API、Ollama/vLLM/LM Studio 本地端点、Codex CLI，及设备端 Qwen3-ASR/SenseVoice/Whisper
- 提供 11 个 stdio MCP 工具供 Claude Code、Cursor、Codex 调用

## 适用场景

- 双手离开键盘，用语音完成演示文稿、笔记整理等桌面操作
- 在本地模型环境下自托管桌面语音控制流程
- 通过 MCP 让编码 Agent 具备屏幕操作工具
- Windows 上实现类似 Freefall 的跨平台语音桌面控制

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7:  One sentence. Hands free. Cross-platform Skydive &amp; Freefall desktop voice agent for macOS &amp; Windows — contr
> L61: |**Models, Local ASR &amp; Languages**|**English &amp; Mandarin**; BYOK, **Ollama / vLLM**, Codex CLI, on-device **
> L102: Unlike foreground-only **Skydive** tools that hijack your cursor, StarDive defaults to silent **Background** contr

## 星数曲线

```mermaid
xychart-beta
    title "starixs/StarDive 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1668
    line [49, 87, 283, 539, 708, 810, 922, 1031, 1416, 1521]
```

2026-12-21 49 → 2026-12-31 1,521（+1,472）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `472d1b75fbd3` · [字段定义](../../DATASET.md)*
