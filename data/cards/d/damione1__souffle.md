# damione1/souffle

⭐ 30 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/damione1/souffle) · [官网](usesouffle.app) · 个人维护

**macOS 本地隐私会议转写与听写应用：全程设备端、无需云端与 API key**

面向 macOS（Apple Silicon）的本地语音应用：实时听写输入到任意应用、区分说话人（Me/Them）的会议实时转写，支持打开 WAV/M4A/MP3 音频文件转写；实验性提供设备端摘要（决策与行动项），转写可经语言模型改写后粘贴并按应用配置风格。以 Homebrew cask 或签名 dmg 分发，Rust + Slint 编写，内置 MCP server 供 AI 助手调用，GPL v3 许可，无内置云服务、账号或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端实时会议转写，实时区分 Me 与 Them 说话人
- 听写文本可经语言模型改写，并为每个应用配置风格
- 支持拖入 WAV/M4A/MP3 文件用同一语音模型转写
- 内置 MCP server 与命令行，供 AI 助手接入

## 适用场景

- 在任意应用中语音输入而不用打字
- 会议期间本地实时转写并区分自己与他人发言
- 把已有录音文件转成文字存入历史
- 让本地 AI 助手通过 MCP 访问转写记录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Private speech-to-text for macOS, local by default.
> L7:  Dictate into any app, transcribe meetings that tell your voice from everyone else's, and get
> L18:  Live meeting transcription running fully on-device, separating Me from Them in real time

## 星数曲线

```mermaid
xychart-beta
    title "damione1/souffle 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-03 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ffab0380579d` · [字段定义](../../DATASET.md)*
