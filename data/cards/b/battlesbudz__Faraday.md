# battlesbudz/Faraday

⭐ 25 · Kotlin · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/battlesbudz/Faraday) · 个人维护

**Android 全离线语音 AI 代理：本地运行 Gemma 对话**

一款 Android 应用，通过 LiteRT-LM 在手机端运行 Gemma 4 模型，配合 Whisper 语音识别与 Piper 语音输出，实现语音与文本对话、唤醒词监听、全双工打断、工具调用（音量/媒体/应用控制）、跨会话自动记忆与照片描述。全部推理在设备上完成，无云服务、无账号、无 API key，模型下载后可飞行模式使用。需 Android 11+，建议 12 GB 内存与约 3 GB 以上存储；以 APK 形式分发，源码可用但禁止商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemma 4 通过 LiteRT-LM 全程在设备端推理，无云依赖
- 唤醒词（"Hey Jarvis"）支持锁屏与后台监听，全双工音频可打断回复
- 自动跨会话记忆，可查看、修正与擦除本地记忆
- 可导出对话性能指标为 JSON/CSV

## 适用场景

- 不联网环境下用语音与 AI 对话
- 隐私敏感场景下本地保存对话与记忆
- 语音控制手机的音量、媒体与已装应用
- 离线对照片生成设备端描述

## 场景标签

`语音 Agent` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L5:  The conversation runs on your phone, including speech recognition, AI inference, and the spoken reply.
> L7: Faraday runs Google's Gemma 4 models entirely on your Android phone through LiteRT-LM, with Whisper speech recogniti

## 星数曲线

```mermaid
xychart-beta
    title "battlesbudz/Faraday 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 19 --> 26
    line [20, 21, 22, 23, 24, 25, 25]
```

2026-12-02 20 → 2026-12-31 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5187e09d0038` · [字段定义](../../DATASET.md)*
