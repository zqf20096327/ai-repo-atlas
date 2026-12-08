# dineshsoudagar/local-llms-on-android

⭐ 532 · Kotlin · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dineshsoudagar/local-llms-on-android) · 个人维护

**把 Android 手机变成本地 LLM 服务器与离线私人聊天应用**

面向 Android 用户的本地推理应用：离线聊天、PDF/图片/音频问答（OCR 与 Whisper 转录）、离线听写，并可作为局域网服务器向同网设备提供 OpenAI 兼容 API 与浏览器 Web UI。内置 Gemma 4、Qwen、DeepSeek R1 Distill 等 LiteRT/ONNX 模型，支持从设备存储导入 .litertlm 自定义模型（beta）。GitHub 提供免费 APK；Google Play 版额外提供 GGUF/Hugging Face 导入与 €2.99 买断的 Pro 工具（翻译、图像工具等）。模型不打包进 APK，需安装后在设备上下载。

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

- 局域网服务器提供 OpenAI 兼容 API 与浏览器 Web UI
- 离线聊天、OCR 文档问答、Whisper 离线听写与音频转录
- 内置 LiteRT/ONNX 模型并支持导入 .litertlm 自定义模型
- 上下文长度按设备内存自动封顶，推荐 8K 基线

## 适用场景

- 在无网环境下私人聊天并阅读 PDF/图片/音频
- 把手机作为家庭局域网的共享推理端点
- 在低端或高端手机上选择适配型号的模型运行

## 场景标签

`聊天机器人` `文档问答` `OCR` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Turn your Android phone into a **local LLM server for your home network**, or chat privately on-device with text, im
> L76: - 📱 **Local inference:** Run models on your phone with ONNX or LiteRT, offline after installation.
> L105: - 🌐 **LAN server:** Serve the phone's selected model to devices on the same private network.
> L108: - 🔌 **OpenAI-compatible API:** Connect compatible clients through model and chat-completion endpoints.

## 星数曲线

```mermaid
xychart-beta
    title "dineshsoudagar/local-llms-on-android 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 481 --> 536
    line [485, 486, 488, 489, 492, 493, 496, 498, 500, 502, 507, 511, 514, 515, 517, 518, 519, 520, 522, 523, 526, 529, 532, 532]
```

2026-11-08 485 → 2026-12-08 532（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9a4e43eab9e5` · [字段定义](../../DATASET.md)*
