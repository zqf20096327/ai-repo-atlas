# dineshsoudagar/local-llms-on-android

⭐ 547 · Kotlin · MIT · 推送 2026-12-20 · [GitHub](https://github.com/dineshsoudagar/local-llms-on-android) · 个人维护

**在 Android 手机离线运行本地 LLM 并提供局域网 API 的应用**

Android 应用，把手机变为本地 LLM 推理端点：支持 Gemma 4、Qwen3、DeepSeek R1 Distill 等内置 LiteRT/ONNX 模型，也可导入自有 .litertlm 文件。功能覆盖流式聊天、多模态输入（图片 OCR、PDF、音频、Whisper 离线转写）、BM25 文档问答、离线听写，并在局域网提供 OpenAI 兼容 API 与浏览器 Web UI。推理与数据保持在设备上，模型不打包在 APK 内，需安装后另行下载。GitHub APK 版不含 GGUF 导入、翻译与图像生成等 Google Play 版功能，后者含 €2.99 一次性 Pro 工具。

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

- ONNX 与 LiteRT 双后端，内置 Qwen2.5/Qwen3/DeepSeek R1/Gemma 4 模型
- 局域网 OpenAI 兼容 API 与 Web UI，可作为共享推理端点
- 离线语音听写与音频转写（Whisper tiny int8 备选路径）
- PDF/扫描件 OCR 与 BM25 检索式文档问答

## 适用场景

- 在无网络环境下用手机离线聊天和读文档
- 把手机模型作为家庭局域网内其他设备的推理后端
- 对扫描 PDF 和照片做 OCR 与问答
- 用离线翻译和文生图工具处理旅行场景

## 场景标签

`聊天机器人` `文档问答` `OCR` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L1: # 🤖 Pocket LLM for Android (Local LLM Server, Offline & Private)
> L3: Turn your Android phone into a **local LLM server for your home network**, or chat privately on-device with text, im
> L76: - 📱 **Local inference:** Run models on your phone with ONNX or LiteRT, offline after installation.

## 星数曲线

```mermaid
xychart-beta
    title "dineshsoudagar/local-llms-on-android 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 498 --> 551
    line [502, 507, 511, 514, 515, 517, 518, 519, 520, 522, 523, 526, 529, 532, 529, 530, 532, 534, 537, 540, 543, 544, 546, 545, 547]
```

2026-11-22 502 → 2026-12-21 547（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `671c9007fde2` · [字段定义](../../DATASET.md)*
