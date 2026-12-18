# LonePheasantWarrior/TalkifyTTS

⭐ 436 · Kotlin · MIT · 推送 2026-12-17 · [GitHub](https://github.com/LonePheasantWarrior/TalkifyTTS) · [官网](https://talkify.private-cloud.site) · 个人维护 · 中文 README

**安卓系统级 TTS 引擎：在任意朗读应用中用云端大模型发音**

Talkify 是一款 Android 系统级文字转语音引擎，安装后设为默认 TTS，即可在 Legado、Google Play 图书等支持 TTS 的应用中朗读。接入微软 Azure、火山引擎、腾讯云、阿里云百炼、MiniMax、小米 MiMo、Google Gemini、OpenAI 八家云端服务（多数需自填 API Key，Azure 45 种音色免 Key），并内置 ZipVoice-Distill 本地离线模型（sherpa-onnx，约 200 MB 按需下载，仅限非商业用途）。支持旁白/对白分角色配音、流式合成与分块预取、自定义 API 地址与代理。APK 从 Releases 下载，支持 Android 7.0 至 17。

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

- 系统级 TTS 引擎，任意支持 TTS 的应用可调用
- 8 家云端大模型供应商可随时切换
- 内置 ZipVoice-Distill 本地离线合成，12 个中文音色，断网可用
- 沉浸式朗读：自动区分旁白、对白并按角色分配音色

## 适用场景

- 在开源阅读等应用里用大模型音色朗读小说
- 为角色对白自动分配不同音色做沉浸式听书
- 断网环境下用本地模型离线朗读中文文本

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7:  一款 Android 系统级 TTS 引擎。安装一次，即可在 Legado（开源阅读）、Google Play 图书等任意支持 TTS 的应用中，使用 8 家云端大模型与本地离线音色朗读。
> L33: |**8 家云端大模型**|阿里云百炼、火山引擎、腾讯云、微软 Azure、MiniMax、小米 MiMo、Google Gemini、OpenAI，随时切换。|
> L34: |**本地离线合成**|ZipVoice-Distill（sherpa-onnx）内置 12 个中文音色，约 200 MB 按需下载，合成不上传、无调用费用。|

## 星数曲线

```mermaid
xychart-beta
    title "LonePheasantWarrior/TalkifyTTS 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 400 --> 439
    line [403, 406, 407, 408, 409, 410, 414, 416, 419, 422, 424, 423, 425, 426, 428, 431, 433, 436]
```

2026-11-19 403 → 2026-12-18 436（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `913cfd627672` · [字段定义](../../DATASET.md)*
