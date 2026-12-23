# SEAbdulbasit/OfflineAI-KMP

⭐ 68 · Kotlin · 推送 2026-12-12 · [GitHub](https://github.com/SEAbdulbasit/OfflineAI-KMP) · 个人维护

**Android/iOS 上完全离线运行 Gemma 模型的跨平台聊天应用**

基于 Kotlin Multiplatform 与 Compose Multiplatform 的应用，在 Android 和 iOS 设备本地运行 Google Gemma LLM，无需联网。推理统一由 LiteRT-LM 承担（Android 用 Kotlin API，iOS 用 Swift 包装），Android 尝试 GPU 后回退 CPU，iPhone 使用 Metal。提供聊天流式输出、图片/PDF 附件、多模型导入管理、参数调节，以及小票 OCR 表单填写、笔记要点提取、本地 FAQ 引用等离线演示。模型需自行从 Kaggle 或 Hugging Face 下载导入，受 Gemma 使用条款约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全离线推理：对话数据不上传，仅靠设备端 LiteRT-LM 运行 Gemma 模型
- 单一代码库覆盖 Android/iOS，95%+ 代码共享（Kotlin Multiplatform + Compose Multiplatform）
- 支持导入多个 .litertlm/.bin 模型并管理，可调 temperature/max tokens/top-p
- 离线演示：小票 OCR 填表、笔记转行动项、本地 FAQ 带来源引用

## 适用场景

- 在无网络环境下使用设备端 Gemma 进行对话
- 拍照识别小票并自动填表，字段可人工复核
- 在本地文档 FAQ 中提问并获得带引用的回答

## 场景标签

`AI 助手` `OCR` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L8: A **Kotlin Multiplatform** (KMP) application that runs Google's **Gemma LLM** completely offline on Android and iOS 
> L10:  Your conversations stay private. No internet required. 100% on-device AI.
> L37: |💬 **Real-time Streaming**|See AI responses as they're generated token by token|

## 星数曲线

```mermaid
xychart-beta
    title "SEAbdulbasit/OfflineAI-KMP 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-13", "2026-12-14", "2026-12-23"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-11-24 66 → 2026-12-23 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1fa427a98772` · [字段定义](../../DATASET.md)*
