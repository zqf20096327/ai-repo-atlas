# SEAbdulbasit/OfflineAI-KMP

⭐ 68 · Kotlin · 推送 2026-12-12 · [GitHub](https://github.com/SEAbdulbasit/OfflineAI-KMP) · 个人维护

**开发者在 Android/iOS 离线运行 Gemma 模型的 KMP 聊天应用**

基于 Kotlin Multiplatform 与 Compose Multiplatform 的示例应用，在 Android 与 iOS 设备上完全离线运行 Google Gemma 模型，两端统一使用 LiteRT-LM 作为推理层（已从 MediaPipe 迁移）。功能包括逐 token 流式输出、图片与 PDF 附件、温度/top-p/最大 token 参数配置、多模型导入与管理。聊天工具路径解析模型生成的 JSON 并分发应用动作。构建需 Android Studio、Xcode 16+、JDK 17+、Kotlin 2.4.0；模型需从 Kaggle 或 Hugging Face 另行下载（.litertlm 或 .bin）。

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

- 单一代码库（95%+ 共享）覆盖 Android 与 iOS，统一使用 LiteRT-LM 推理
- 完全离线运行 Gemma 模型，对话不经过网络
- 支持多模型导入管理、流式输出与采样参数配置
- 附离线演示：笔记转行动项抽取与带来源引用的本地 FAQ

## 适用场景

- 在无网络环境下在手机上进行本地大模型对话
- 作为 KMP 集成端侧 LLM 推理的参考实现
- 在同一应用内对比不同 Gemma 模型文件的表现

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: A **Kotlin Multiplatform** (KMP) application that runs Google's **Gemma LLM** completely offline on Android and iOS 
> L10:  Your conversations stay private. No internet required. 100% on-device AI.
> L178: |LiteRT-LM|0.11.0|Android|On-device LLM inference|

## 星数曲线

```mermaid
xychart-beta
    title "SEAbdulbasit/OfflineAI-KMP 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-11-18 66 → 2026-12-17 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `acfa374ea760` · [字段定义](../../DATASET.md)*
