# dineshsoudagar/local-llms-on-android

⭐ 547 · Kotlin · MIT · 推送 2026-12-21 · [GitHub](https://github.com/dineshsoudagar/local-llms-on-android) · 个人维护

**把 Android 手机变成离线本地 LLM 服务器与隐私聊天应用**

Pocket LLM 是一个 Android 应用：在手机本地运行 Gemma 4、Qwen、DeepSeek R1 等模型，支持离线多轮聊天、图片/PDF/音频问答（含 OCR 与 BM25 检索）、离线 Whisper 听写。可通过局域网服务器将手机模型暴露为 OpenAI 兼容 API 与 Web UI。GitHub 提供 APK（v1.7.1），Google Play 版本功能更全：GGUF/Hugging Face 导入、离线翻译 27+ 语言、图像生成等，后者以 €2.99 一次性付费解锁 Pro 工具。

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

- 本地推理支持 ONNX 与 LiteRT 双后端，安装模型后全程离线
- 局域网服务器提供 Web UI 与 OpenAI 兼容 API（/v1 端点）
- 文档问答：PDF OCR、BM25 检索、页码/时间戳引用
- 离线 Whisper 听写与音频转录（tiny int8，约 100 MB 下载）

## 适用场景

- 在无网络环境下用手机私有聊天与读 PDF
- 把手机当作家庭局域网的共享推理端点
- 离线翻译和手机端图像生成（Google Play 版）
- 用浏览器或 OpenAI 兼容客户端调用手机上的模型

## 场景标签

`聊天机器人` `文档问答` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L3: Turn your Android phone into a **local LLM server for your home network**, or chat privately on-device with text, im
> L78: - 📱 **Local inference:** Run models on your phone with ONNX or LiteRT, offline after installation.
> L107: - 🌐 **LAN server:** Serve the phone's selected model to devices on the same private network.

## 星数曲线

```mermaid
xychart-beta
    title "dineshsoudagar/local-llms-on-android 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 503 --> 551
    line [507, 511, 514, 515, 517, 518, 519, 520, 522, 523, 526, 529, 532, 529, 530, 532, 534, 537, 540, 543, 544, 546, 545, 547, 547]
```

2026-11-24 507 → 2026-12-23 547（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1f77b7f404c5` · [字段定义](../../DATASET.md)*
