# mohitraj8503/JARVIS-Mark-LVII

⭐ 18 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/mohitraj8503/JARVIS-Mark-LVII) · 个人维护

**Windows 桌面 AI 语音助手：语音控制、屏幕自动化与集成**

面向 Windows 的桌面 AI 助手，以 PyQt6 全息 HUD 为界面，通过语音唤醒、Whisper 本地语音识别与 Piper 语音合成提供语音交互；AI 引擎支持 Gemini API 或本地 Ollama。提供鼠标/键盘/窗口等 Windows 屏幕控制与 UI 自动化、应用内 YouTube 播放，以及 Gmail、Drive、Calendar、WhatsApp 的 OAuth2 集成。提供 JARVIS-Setup.exe 安装包（免管理员、无需 Python/Node.js），API key 经 Windows DPAPI 本地加密；也可从源码运行（需 Python 3.11+）。许可为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live / 本地 Whisper STT / Piper TTS 的语音链路与唤醒词
- PyQt6 实时音频驱动的 3D 全息 HUD 与系统遥测显示
- Windows 屏幕控制与 UI 自动化（鼠标/键盘/剪贴板/窗口）
- Gmail、Drive、Calendar、WhatsApp 的 OAuth2 显式连接与独立开关

## 适用场景

- 在 Windows 上通过语音让助手执行桌面操作与文件整理
- 在 HUD 内直接搜索并播放 YouTube 视频
- 语音收发 WhatsApp 消息或清理 Gmail/Drive

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Windows AI Desktop Assistant · 3D Holographic HUD · Voice &amp; Screen Automation · Real Integrations
> L41:     CORE --> LLM["AI Engine (core/gemini.py · Ollama)"]
> L59: |**Voice & Wake Word**|Gemini Live, local Whisper STT, Piper TTS, push-to-talk & wake-word|

## 星数曲线

```mermaid
xychart-beta
    title "mohitraj8503/JARVIS-Mark-LVII 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 7 --> 19
    line [8, 17, 16, 17, 18, 18]
```

2026-12-12 8 → 2026-12-20 18（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2751e263c311` · [字段定义](../../DATASET.md)*
