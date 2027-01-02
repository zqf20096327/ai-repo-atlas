# dineshsoudagar/local-llms-on-android

⭐ 558 · Kotlin · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dineshsoudagar/local-llms-on-android) · 个人维护

**在 Android 手机上离线运行本地 LLM 并提供局域网服务端**

Android 应用：通过 LiteRT/ONNX Runtime 在手机本地推理 Gemma 4、Qwen3、DeepSeek R Distill 等模型，支持离线多轮聊天、图片/PDF 问答（OCR+BM25 检索）、离线 Whisper 语音转写；可启动局域网服务器，通过 OpenAI 兼容 API 与浏览器 Web UI 向同网设备提供推理端点。GitHub 版提供 APK，模型不打包、需装后在设备上下载；Google Play 版额外提供 GGUF/Hugging Face 导入、离线翻译、图像生成等 Pro 功能（€2.99 一次性）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX 与 LiteRT 双后端，覆盖低配到旗舰手机的多档内置模型
- 局域网服务器提供 OpenAI 兼容 API 与浏览器 Web UI
- PDF/图片问答：OCR 提取 + BM25 选取相关段落
- 离线 Whisper 转写与听写，推理与数据留在设备上

## 适用场景

- 无网络环境下在手机上私密聊天与读文档
- 把手机作为家庭局域网内其他设备的 LLM 推理端点
- 离线拍照翻译或多语言听写

## 场景标签

`聊天机器人` `文档问答` `语音识别` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L79: - 📱 **Local inference:** Run models on your phone with ONNX or LiteRT, offline after installation.
> L108: - 🌐 **LAN server:** Serve the phone's selected model to devices on the same private network.
> L111: - 🔌 **OpenAI-compatible API:** Connect compatible clients through model and chat-completion endpoints.

## 星数曲线

```mermaid
xychart-beta
    title "dineshsoudagar/local-llms-on-android 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 520 --> 560
    line [523, 526, 529, 532, 529, 530, 532, 534, 537, 540, 543, 544, 546, 545, 547, 548, 550, 551, 552, 554, 557, 557]
```

2026-12-04 523 → 2027-01-02 557（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `406fb582fc22` · [字段定义](../../DATASET.md)*
