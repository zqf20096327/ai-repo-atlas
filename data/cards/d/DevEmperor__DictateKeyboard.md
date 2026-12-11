# DevEmperor/DictateKeyboard

⭐ 359 · Kotlin · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/DevEmperor/DictateKeyboard) · [官网](https://dictatekeyboard.com) · 个人维护

**给 Android 用户的 AI 语音听写键盘：实时转写与改写**

面向 Android 的系统级键盘应用，核心是语音听写与实时转写：按住麦克风说话，文字以带标点的形式实时输入任意应用。转写引擎可选云端（OpenAI Whisper、Gemini、Deepgram、Soniox、ElevenLabs 等）或手机本地下载的模型（Whisper、Parakeet、Canary、Dolphin 等），支持百种语言。供电方式四种：自有 API key、自建服务器、纯离线设备模型或预付额度，可设回退链。另有 AI 改写提示词、滑行输入、 Wear OS 版本、转写历史与文件导出。Google Play 收费分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可切换云端/设备端转写引擎，支持一百多种语言的实时标点转写
- 四种供电方式（API key/自建服务器/设备端模型/预付额度）并可设回退
- 作为系统级语音输入注册，可从其他键盘的麦克风键调用
- AI 改写提示词（翻译/摘要/正式化）与自由语音命令

## 适用场景

- 在任意应用里用语音代替打字输入文字
- 把语音消息分享给键盘直接转写成可搜索文本
- 完全离线环境下的设备端听写与翻译

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: A powerful AI keyboard for dictation, real-time transcription and typing — with Whisper and many
> L53: **Dictate** is an easy-to-use keyboard for transcribing and dictating. The speech engine is
> L68: There are four ways to power it, and you pick one during setup: **your own API key** with the

## 星数曲线

```mermaid
xychart-beta
    title "DevEmperor/DictateKeyboard 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 315 --> 363
    line [319, 320, 322, 323, 324, 327, 330, 332, 334, 336, 339, 342, 344, 345, 351, 355, 356, 359, 359]
```

2026-11-12 319 → 2026-12-11 359（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3fb3e82b6a78` · [字段定义](../../DATASET.md)*
