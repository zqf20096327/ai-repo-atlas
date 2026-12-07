# siva-sub/NekoSpeak

⭐ 217 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/siva-sub/NekoSpeak) · 个人维护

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
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 183 --> 220
    line [186, 197, 198, 199, 200, 202, 203, 204, 206, 207, 208, 209, 208, 211, 213, 215, 217, 217]
```

2026-11-07 186 → 2026-12-07 217（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ebcf3fbfe641` · [字段定义](../../DATASET.md)*
