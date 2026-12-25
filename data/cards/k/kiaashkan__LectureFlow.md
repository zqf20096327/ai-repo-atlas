# kiaashkan/LectureFlow

⭐ 59 · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/kiaashkan/LectureFlow) · [官网](https://lflow.kia.loc.cc) · 个人维护

**给学生：把课堂录音转成完整文字稿**

一个部署在 Cloudflare Workers 上的讲座语音转文字应用：上传录音后调用 Groq 的 Whisper（Large v3 / Large v3 Turbo，用户可选）生成完整转录文本，支持复制或导出为 .txt/PDF。针对长录音，浏览器端自动分块处理；音频先转为优化 WAV 再处理。界面支持 11 种语言及深浅色模式，另有开源 Android 客户端。转录目前仅支持英语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端自动分块，支持一小时以上的长录音
- 可选 Whisper Large v3 / Turbo 两种转写模型
- 导出 .txt 与 PDF，附开源 Android 客户端
- Serverless 部署于 Cloudflare Workers，依赖免费额度

## 适用场景

- 把整节课的录音转成文字稿复习
- 后排嘈杂环境下录制的课堂音频转文字
- 自部署一个供同学使用的免费转录服务

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: AI-powered speech-to-text for lectures.
> L24: * 🎙 **Transcription** — converts audio to text using Groq Whisper. You choose the model:
> L33: * ☁️ **Serverless deployment on Cloudflare Workers**

## 星数曲线

```mermaid
xychart-beta
    title "kiaashkan/LectureFlow 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 51 --> 60
    line [52, 59, 59]
```

2026-12-21 52 → 2026-12-25 59（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2a09a688a4f7` · [字段定义](../../DATASET.md)*
