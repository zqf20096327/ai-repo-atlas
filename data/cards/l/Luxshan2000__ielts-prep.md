# Luxshan2000/ielts-prep

⭐ 26 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Luxshan2000/ielts-prep) · 个人维护

**离线优先的雅思备考桌面应用，含 AI 口语考官与评分**

面向雅思考生的 Electron 桌面应用，围绕 Python sidecar 构建，覆盖听说读写四项练习：口语提供基于 pipecat 的实时语音考官对话并按四项标准评分，写作提供逐字标注与改写循环，阅读/听力提供自动判题与本地 TTS 合成音频，另有 FSRS 词库、语法大纲与分级测试。模型由用户自行配置，支持本地 Ollama 或 OpenRouter 云端；数据存本地 SQLite，无账号无遥测。提供 Windows/macOS 安装包与浏览器版，语音扩展约需 750 MB 安装空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时 WebRTC 语音考官（pipecat + Silero VAD），输出四项标准评分与逐句证据
- 写作逐字偏移标注、改写循环与 band 8/9 范文生成
- 听力音频由 Kokoro TTS 在本机合成并缓存，测试文件仅含文本脚本
- 496 张口语音频卡、12 套阅读测试、7 套听力测试及 FSRS 词库

## 适用场景

- 在没有监考的条件下完整模拟口语三部分考试
- 让 AI 逐句批改作文并给出评分依据
- 离线练习听力与阅读并自动判题复盘
- 从错题自动生成 FSRS 词库进行记忆训练

## 场景标签

`语音 Agent` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L8:  All four skills, a live AI voice examiner you actually talk to, and band-descriptor scoring — running against AI mo
> L49: - **A live voice examiner** — real-time WebRTC conversation over pipecat 1.5, SmallWebRTCTransport and Silero VAD. 
> L162: Ollama on this computer, which is free, or an

## 星数曲线

```mermaid
xychart-beta
    title "Luxshan2000/ielts-prep 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 21 --> 28
    line [22, 24, 25, 27, 26, 26]
```

2026-12-04 22 → 2027-01-02 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f2b288b7d228` · [字段定义](../../DATASET.md)*
