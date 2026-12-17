# LonePheasantWarrior/TalkifyTTS

⭐ 433 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/LonePheasantWarrior/TalkifyTTS) · [官网](https://gitee.com/LonePheasantWarrior/talkify) · 个人维护 · 中文 README

**Android 系统级 TTS 引擎：在任意阅读应用中使用云端大模型朗读**

安装后注册为 Android 系统默认「文字转语音」引擎，供 Legado、Google Play 图书等任意支持 TTS 的应用调用。接入 8 家云端供应商（Azure、火山引擎、腾讯云、阿里云百炼、MiniMax、小米 MiMo、Google Gemini、OpenAI），用户填入 API Key 后切换；Azure 45 种音色与本地 ZipVoice-Distill 离线模型（sherpa-onnx，约 200 MB 按需下载）开箱即用。支持旁白/对白角色分音色、分块流式合成预取、自定义 API 地址与代理。APK 从 Releases 下载，支持 Android 7.0+ 多 ABI。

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

- 统一封装为系统 TextToSpeechService，任意支持 TTS 的应用可直接调用
- 8 家云端大模型供应商可随时切换，Azure 音色无需 API Key
- 本地离线合成 12 个中文音色，断网可用且不上传数据
- 按角色分配音色的沉浸式朗读与长文分块预取

## 适用场景

- 在 Legado 等阅读软件中用大模型音色朗读小说
- 为无障碍朗读场景配置系统级中文 TTS
- 离线场景下用本地模型合成语音朗读

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7:  一款 Android 系统级 TTS 引擎。安装一次，即可在 Legado（开源阅读）、Google Play 图书等任意支持 TTS 的应用中，使用 8 家云端大模型与本地离线音色朗读。
> L31: |**8 家云端大模型**|阿里云百炼、火山引擎、腾讯云、微软 Azure、MiniMax、小米 MiMo、Google Gemini、OpenAI，随时切换。|
> L56: - **分层清晰**：MVVM + Clean Architecture，`domain / service / infrastructure / ui` 单向依赖；云端供应商与本地引擎统一封装为标准 `TextToSpeechS

## 星数曲线

```mermaid
xychart-beta
    title "LonePheasantWarrior/TalkifyTTS 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 399 --> 436
    line [402, 403, 406, 407, 408, 409, 410, 414, 416, 419, 422, 424, 423, 425, 426, 428, 431, 433]
```

2026-11-18 402 → 2026-12-17 433（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b4af7531a5d4` · [字段定义](../../DATASET.md)*
