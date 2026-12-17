# dineshsoudagar/local-llms-on-android

⭐ 544 · Kotlin · MIT · 推送 2026-12-09 · [GitHub](https://github.com/dineshsoudagar/local-llms-on-android) · 个人维护

**在 Android 手机本地离线运行 LLM 的聊天与服务端应用**

Android 应用，把手机作为本地推理设备：内置 Gemma 4、Qwen3、DeepSeek R1 Distill 等 LiteRT/ONNX 模型，支持多轮流式聊天、PDF/图片/音频附件（含 OCR 与离线 Whisper 转写）、BM25 文档问答。提供 LAN 服务器模式，暴露 OpenAI 兼容 API 与浏览器 Web UI，供同一局域网内其他设备调用。模型不打包在 APK 内，安装后按需在设备上下载。GitHub 版为免费 APK；Google Play 版含 €2.99 一次性付费的 Pro 工具（翻译、图像生成等）。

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

- ONNX 与 LiteRT 双后端，模型可在设备上下载、切换与删除
- LAN 服务器暴露 OpenAI 兼容 API 与浏览器 Web UI
- PDF/图片/音频附件处理，含 OCR 与离线 Whisper 转写
- 导入自定义 .litertlm 模型（beta）

## 适用场景

- 无网络环境下在手机上私密聊天与文档问答
- 把手机当作家庭局域网内的共享推理端点
- 飞行模式下离线翻译或生成图片（Google Play Pro 版）

## 场景标签

`聊天机器人` `文档问答` `OCR` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: Turn your Android phone into a **local LLM server for your home network**, or chat privately on-device with text, im
> L76: - 📱 **Local inference:** Run models on your phone with ONNX or LiteRT, offline after installation.
> L108: - 🔌 **OpenAI-compatible API:** Connect compatible clients through model and chat-completion endpoints.

## 星数曲线

```mermaid
xychart-beta
    title "dineshsoudagar/local-llms-on-android 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 488 --> 549
    line [493, 496, 498, 500, 502, 507, 511, 514, 515, 517, 518, 519, 520, 522, 523, 526, 529, 532, 529, 530, 532, 534, 537, 540, 543, 544]
```

2026-11-18 493 → 2026-12-17 544（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `929f928ab096` · [字段定义](../../DATASET.md)*
