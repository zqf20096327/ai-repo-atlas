# sirKings/ondevice-ai

⭐ 3 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sirKings/ondevice-ai) · 个人维护

**移动端本地/混合 AI 的 Kotlin 多平台库：流式、结构化输出与离线 RAG**

面向 Android 原生、Swift 原生与 Kotlin Multiplatform 的移动端 AI 库，封装系统模型与可下载模型的推理调用，提供流式响应、类型化对象生成、会话记忆与本地文档检索（离线 RAG）。核心机制是统一的共享运行时：应用显式注册本地/远程 provider，云端处理默认拒绝，回退有界且在可见输出开始后停止。当前为实验性 alpha（0.1.0-alpha2），API 与存储格式可能变更；Kotlin 特性 API 未提供完整 Swift Codable/async 封装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Android（ML Kit/LiteRT）、Swift（SwiftPM）与 KMP 三种集成路径
- 统一运行时管理 provider 资格检查与显式授权的云端回退
- 提供结构化输出、会话记忆与本地嵌入检索的 feature API
- 模型不随 SDK 打包，由应用显式管理下载与生命周期

## 适用场景

- 在移动应用内集成离线模型做摘要与问答
- 构建优先本地推理、必要时回退云端的混合功能
- 从本地文档检索相关段落生成回答
- 让 LLM 输出可校验的类型化 Kotlin 对象

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: Build mobile AI features in **native Android**, **native Swift**, or **Kotlin
> L47: - **Native Android** — Kotlin with ML Kit, LiteRT or Gemini.
> L165: Application requests enter the shared runtime, which uses the configured local provider or an explicitly authorize

## 星数曲线

```mermaid
xychart-beta
    title "sirKings/ondevice-ai 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ff88b0b0effb` · [字段定义](../../DATASET.md)*
