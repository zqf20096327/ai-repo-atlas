# kiaashkan/LectureFlow

⭐ 59 · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/kiaashkan/LectureFlow) · [官网](https://lflow.kia.loc.cc) · 个人维护

**面向学生与教师的课堂录音转写工具：生成完整文字稿**

基于 Cloudflare Workers 部署的网页应用：上传讲座录音后调用 Groq 的 Whisper Large v3 / Turbo 模型生成完整文字稿，浏览器端自动将长音频分块以支持一小时以上的录音，处理前自动转为 WAV，结果可复制或导出为 .txt/PDF。界面支持 11 种语言与深浅色模式，另有独立的 Android 客户端仓库。部署需自备 Groq API key；语音转写仅支持英文。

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

- 调用 Groq Whisper Large v3 / Turbo 进行语音转文字
- 浏览器端分块处理，支持一小时以上的长录音
- 文字稿可导出为 .txt 或 PDF
- Serverless 部署于 Cloudflare Workers，另有 Android 客户端

## 适用场景

- 把课堂录音转成完整文字稿
- 研究者将讲座内容存档为文本
- 自部署一个免费额度的转写服务

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: Upload a lecture recording and get the **full transcript** — nothing more, nothing less. LectureFlow does one job a
> L24: * 🎙 **Transcription** — converts audio to text using Groq Whisper. You choose the model:
> L57: |Groq|Audio transcription (Whisper Large v3 / Turbo)|✅ Free|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `91c42e899af2` · [字段定义](../../DATASET.md)*
