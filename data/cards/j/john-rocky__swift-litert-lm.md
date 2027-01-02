# john-rocky/swift-litert-lm

⭐ 32 · Swift · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/john-rocky/swift-litert-lm) · [官网](https://john-rocky.github.io/) · 个人维护

**iOS/Mac 开发者的端侧运行 Gemma 等开源模型的 Swift 包**

封装 Google LiteRT-LM 运行时的 Swift 社区包（非 Google/Apple 官方），让 iPhone/Mac 应用端侧运行 Gemma 4、Qwen3 0.6B 等模型：自动从 Hugging Face 下载模型、检查设备内存、配置 Metal GPU。提供多个产品模块：LiteRTChat（文本/图像/音频/视频聊天）、LiteRTAudio（长录音转文字，导出 srt/vtt）、LiteRTGraph（运行 .tflite 模型）、FM 模式（作为 Apple Foundation Models API 的后端），另有 litert-chat 命令行与从模型链接生成 Xcode 工程的 litert-app 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 SwiftPM 包覆盖聊天、转录、.tflite 推理三种端侧能力
- 作为 Apple Foundation Models API 的自定义后端（iOS 27）
- litert-app 可从 Hugging Face 模型链接生成约 45 行代码的 iPhone 应用工程
- 内存不足时拒绝加载模型而非被系统杀掉，GPU 结果可与 CPU 校验（checked）

## 适用场景

- 在 iPhone/Mac 应用内离线运行 Gemma 4 聊天，含图像与音频输入
- 把一小时以上的录音转成带时间戳的文字并导出字幕
- 在 Swift 中加载任意 .litertlm/.tflite 模型做端侧推理

## 场景标签

`聊天机器人` `语音识别` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3: Run Gemma 4 and other open models inside your iPhone or Mac app. Add one Swift package, and your app downloads the m
> L18: This is a community package over Google's LiteRT-LM runtime. It downloads the model, checks that the device has the
> L239: - iOS 16+ / macOS 13+ for Easy mode, `LiteRTAudio` and `LiteRTGraph`. FM mode requires Xcode 27, and iOS 27 or mac

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/swift-litert-lm 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-04 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fb897497f8a3` · [字段定义](../../DATASET.md)*
