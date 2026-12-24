# john-rocky/coreai-kit

⭐ 128 · Swift · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/john-rocky/coreai-kit) · [官网](https://john-rocky.github.io/coreai-kit/) · 个人维护 · 中文 README

**给 iOS/macOS 开发者的 Swift SDK：一行调用端侧聊天/视觉/语音模型**

社区维护的 Swift 包（BSD-3-Clause，非 Apple 官方），封装 Apple Core AI 端侧运行时：内置 80 条模型目录，按设备选择构建、从 Hugging Face 下载并缓存模型，首次运行无需转换与 API key。提供 CoreAIOps 单行调用（转录/摘要/检测/合成语音等）与 ChatSession、KitVisionModel 等模型级 API；KitLanguageModel 可接入系统 FoundationModels 的 LanguageModelSession，增加工具调用与引导生成。要求 Xcode 27 与 macOS 27/iOS 27 真机，CoreAI 框架不在模拟器 SDK 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 80 条目录条目使用固定 Hugging Face revision，提供自查命令的验证页
- 单行 API 覆盖转录、摘要、检测、TTS 与类型化决策
- KitLanguageModel 桥接系统 LanguageModelSession，支持工具调用与引导生成
- 附 35 个示例工程，含聊天、OCR、目标检测、语音识别等

## 适用场景

- 在 iPhone/Mac 应用里跑端侧 LLM 聊天并保留会话历史
- 离线做文档 OCR、目标检测或语音转文字
- 通过 systemone serve 的 HTTP 接口让非 Swift 程序调用类型化决策
- 用 SwiftUI 快速搭建多平台聊天 demo

## 场景标签

`语音合成` `语音识别` `目标检测` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: Download a tested Core AI model and run it in your Swift app. Core AI is Apple's on-device ML runtime in iOS 27 / ma
> L18: Most tasks take one line. CoreAIKit finds the model and caches it for you:

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/coreai-kit 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 124 --> 129
    line [127, 126, 125, 126, 127, 128, 127, 128]
```

2026-11-25 127 → 2026-12-24 128（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `985c6dce7534` · [字段定义](../../DATASET.md)*
