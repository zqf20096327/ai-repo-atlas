# dineshsoudagar/local-llms-on-android

⭐ 554 · Kotlin · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dineshsoudagar/local-llms-on-android) · 个人维护

**把 Android 手机变成本地 LLM 服务器与离线私聊助手**

一款 Android 应用：在手机上通过 ONNX Runtime 或 LiteRT 运行 Gemma 4、Qwen3、DeepSeek R1 Distill 等模型，支持安装后完全离线的聊天、图片/PDF 问答（含 OCR）、语音听写与 Whisper 转录。内置 LAN 服务器功能，提供 Web UI 和 OpenAI 兼容 API 端点供同网设备调用，支持自定义 .litertlm 模型导入。GitHub APK 免费但缺少 GGUF 导入与翻译/图像工具；Google Play 版以 €2.99 一次性付费解锁 Pro 工具，模型不打包在 APK 内，需安装后另行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LAN 服务器提供 OpenAI 兼容 API 与浏览器 Web UI
- 离线聊天、PDF/图片问答、Whisper 听写与转录
- 支持 ONNX 与 LiteRT 双后端及 .litertlm 自定义模型导入
- 离线翻译 27+ 语言与端侧图像生成（Google Play Pro）

## 适用场景

- 在手机上离线私密地与本地模型对话
- 在飞机上翻译照片或用手机生成图片
- 把手机作为家庭局域网的推理端点供电脑调用
- 离线转录录音和扫描版 PDF 提问

## 场景标签

`聊天机器人` `图像生成` `语音识别` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L1: # 🤖 Pocket LLM for Android (Local LLM Server, Offline & Private)
> L79: - 📱 **Local inference:** Run models on your phone with ONNX or LiteRT, offline after installation.
> L108: - 🌐 **LAN server:** Serve the phone's selected model to devices on the same private network.

## 星数曲线

```mermaid
xychart-beta
    title "dineshsoudagar/local-llms-on-android 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 517 --> 557
    line [520, 522, 523, 526, 529, 532, 529, 530, 532, 534, 537, 540, 543, 544, 546, 545, 547, 548, 550, 551, 552, 554, 554]
```

2026-12-02 520 → 2026-12-31 554（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `12e615932afd` · [字段定义](../../DATASET.md)*
