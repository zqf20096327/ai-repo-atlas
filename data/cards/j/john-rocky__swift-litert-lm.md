# john-rocky/swift-litert-lm

⭐ 32 · Swift · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/john-rocky/swift-litert-lm) · [官网](https://john-rocky.github.io/) · 个人维护

**iOS/Mac 开发者的 Gemma 4 端侧运行 Swift 包**

封装 Google LiteRT-LM 运行时的社区 Swift 包：一行 SwiftPM 依赖即可在 iPhone 上下载 Gemma 4 E2B（约 2.6 GB，来自 Hugging Face）并在 Metal GPU 上以文本、图像、音频多模态聊天。包负责下载模型、检查设备内存并配置 GPU，内存不足时拒绝加载；另可作为 iOS 27 Apple Foundation Models API 的自定义后端（FM 模式），也可在 macOS 用命令行聊天测试。非 Google/Apple 官方产品。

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

- 一行 SwiftPM 依赖 + 五行代码接入 Gemma 4 端侧推理
- 支持 text/image/audio 多模态输入与视频帧采样
- 可作为 Apple Foundation Models API 的自定义后端（iOS 27）
- 任意 Hugging Face 上的 .litertlm 模型可按同一方式加载

## 适用场景

- 在 iPhone App 中集成端侧 Gemma 4 聊天
- 在 Mac 命令行先试用模型再写应用代码
- 通过 Foundation Models Session 使用本地模型与工具调用
- 为微调模型转换 .litertlm 并分发到 App

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L18: This is a community package over Google's LiteRT-LM runtime. It downloads the model, checks that the device has the
> L22: The simplest way in is `LiteRTChat`. In Xcode, paste the repo URL into **File → Add Package Dependencies…** and add

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/swift-litert-lm 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-12", "2026-12-22"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 32]
```

2026-11-23 32 → 2026-12-22 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ce8d80249014` · [字段定义](../../DATASET.md)*
