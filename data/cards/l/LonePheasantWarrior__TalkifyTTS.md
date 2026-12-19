# LonePheasantWarrior/TalkifyTTS

⭐ 439 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/LonePheasantWarrior/TalkifyTTS) · [官网](https://talkify.private-cloud.site) · 个人维护 · 中文 README

**给 Android 任意应用的系统级 TTS 引擎，可接 10 家云端语音服务**

一款以 Android 系统 TextToSpeechService 形式提供的语音合成引擎：安装并设为默认引擎后，可在 Legado、Google Play 图书等任意支持 TTS 的应用中朗读。接入 10 家云端语音服务（含无需 API Key 的 Azure 43 音色），并内置 ZipVoice-Distill（sherpa-onnx）本地离线合成，约 200 MB 按需下载、断网可用。支持按旁白/对白分配音色的沉浸式朗读、流式低延迟播放、自定义 API 地址与风格指令。Android 7.0+ 可用。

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

- 统一封装为系统级 TextToSpeechService，任意支持 TTS 的应用可调用
- 10 家云端语音服务可随时切换，Azure 43 种音色无需 API Key
- ZipVoice-Distill 本地离线合成，12 个中文音色，下载后断网可用
- 沉浸式朗读：自动区分旁白、对白、应答并按角色分配音色

## 适用场景

- 在开源阅读等阅读软件里用云端/离线音色朗读小说
- 多角色对话文本按角色分配不同音色朗读
- 无 API Key 情况下直接使用 Azure 音色朗读
- 需要断网可用的本地离线语音合成

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7:  一款 Android 系统级 TTS 引擎。安装一次，即可在 Legado（开源阅读）、Google Play 图书等任意支持 TTS 的应用中，使用 10 家云端语音服务与本地离线音色朗读。
> L26: 3. **开始朗读**：在阅读软件里点击朗读即可。Azure 无需 API Key 即可使用；本地模型首次使用时引导下载（约 200 MB），下载后断网可用；其他供应商在 Talkify 中填入自己的 API Key 后即可切换。
> L34: |**本地离线合成**|ZipVoice-Distill（sherpa-onnx）内置 12 个中文音色，约 200 MB 按需下载，合成不上传、无调用费用。|

## 星数曲线

```mermaid
xychart-beta
    title "LonePheasantWarrior/TalkifyTTS 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 403 --> 442
    line [406, 407, 408, 409, 410, 414, 416, 419, 422, 424, 423, 425, 426, 428, 431, 433, 436, 439]
```

2026-11-20 406 → 2026-12-19 439（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5a32ccfa96cb` · [字段定义](../../DATASET.md)*
