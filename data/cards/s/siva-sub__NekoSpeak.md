# siva-sub/NekoSpeak

⭐ 244 · C++ · MIT · 推送 2026-12-09 · [GitHub](https://github.com/siva-sub/NekoSpeak) · 个人维护

**为 Android 用户提供完全离线的设备端文本转语音**

接入 Android 系统文本转语音服务的应用，在设备上生成语音，基础语音离线可用，可选模型与语音包需一次性下载，无需账号或云端合成。内置 Piper、Paradee、Mithi、Indic 等语音库，可选 Kokoro、Supertonic、KittenTTS、Pocket-TTS、Phonon、Reverb 等模型；支持通过录音在本地克隆英语或多语言声音，并提供 24 个语音库在真机上的 RTF 基准表。源码以 Android Studio 工程提供，构建需 SDK 与 NDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Android TTS 服务向任意阅读应用提供设备端语音合成
- 支持 24 个语音库，含多语言与 10 种印度语言语音
- Pocket/Reverb 本地录音克隆声音，数据不上传服务器
- 附真机基准表（首音延迟与 RTF 中位数）

## 适用场景

- 在 MoonReader、ReadEra 等阅读应用中离线朗读书籍和文档
- 为无法使用云服务的设备提供隐私语音输出
- 用录制的声音创建本地自定义语音

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: Read a selection, a book or a document aloud through Android’s text-to-speech service. Speech is generated on the de
> L52: |Kokoro v1.0|Optional graph and voice pack|Select a voice for the language you want, including Mandarin. Installati
> L58: |Reverb-TTS Q8|Optional, about 875 MB; ARM64, Android 9+|Sixteen presets in seven languages, plus local cloning fro

## 星数曲线

```mermaid
xychart-beta
    title "siva-sub/NekoSpeak 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 205 --> 247
    line [209, 208, 211, 213, 215, 217, 220, 223, 226, 228, 230, 236, 237, 239, 240, 242, 244, 244]
```

2026-11-28 209 → 2026-12-27 244（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ebcf3fbfe641` · [字段定义](../../DATASET.md)*
