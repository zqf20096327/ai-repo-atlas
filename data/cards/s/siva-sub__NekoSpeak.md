# siva-sub/NekoSpeak

⭐ 215 · Kotlin · MIT · 推送 2026-12-02 · [GitHub](https://github.com/siva-sub/NekoSpeak) · 个人维护

**Android 离线本地 TTS 引擎：接入系统朗读服务生成语音**

一款 Android 文本转语音应用，注册为系统 TTS 引擎后可在任意朗读场景使用；语音在设备端通过 ONNX Runtime 生成，起步语音离线可用，扩展模型与语音需一次性下载，无需账号或云端合成。支持 Pocket-TTS、Reverb、Phonon 等模型，提供录音克隆语音（Pocket/Reverb）、预设/导入语音（Phonon）与多语言朗读。提供三种架构 APK（ARM64/ARMv7/Universal），源码可按 tag 构建。升级时卸载重装会丢失已下载模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册为 Android 系统 TTS 引擎，语音全程在设备端生成
- 离线优先：起步语音离线可用，朗读与录音不上传数据
- 支持多种模型（Kokoro/KittenTTS/Pocket/Piper/Reverb/Phonon）与多语言语音库
- 提供录音克隆语音与 Gradium 语音文件导入

## 适用场景

- 在无网络环境下让手机朗读书籍和文档
- 为言语障碍者提供可定制的设备端语音输出
- 在 MoonReader 等阅读应用中替换云端 TTS

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: Read a selection, a book or a document aloud through Android’s text-to-speech service. Speech is generated on the de
> L35: 1. In Android’s **Text-to-speech output** settings, select **NekoSpeak** as the preferred engine.

## 星数曲线

```mermaid
xychart-beta
    title "siva-sub/NekoSpeak 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 184 --> 217
    line [192, 186, 197, 198, 199, 200, 202, 203, 204, 206, 207, 208, 209, 208, 211, 213, 215, 215]
```

2026-11-01 192 → 2026-12-04 215（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f81c1b5cac01` · [字段定义](../../DATASET.md)*
