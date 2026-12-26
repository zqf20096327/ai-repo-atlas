# kekko7072/flutter_local_ai

⭐ 53 · Dart · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kekko7072/flutter_local_ai) · [官网](https://pub.dev/packages/flutter_local_ai) · 个人维护

**Flutter 插件：调用系统自带 AI 模型做本地推理**

面向 Flutter 开发者的本地 AI 推理插件，通过原生 OS API 访问系统管理的模型：Android Gemini Nano（ML Kit GenAI/AICore）、Apple FoundationModels/PCC、Windows AI Foundry、Chrome Prompt API，应用不打包模型权重。提供文本生成（阻塞/流式）、JSON Schema 约束输出、工具调用与 generative UI，支持会话管理与预热的执行策略（默认仅本地，云回退需显式 opt-in）。要求 Flutter 3.44+/Dart 3.12+，各平台能力矩阵标注了已验证与未验证项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零打包模型：通过原生 API 使用 OS 管理的模型（iOS FoundationModels、Android Gemini Nano、Windows AI Foundry、Chrome Prompt API）
- 文本生成、流式输出、JSON Schema 结构化输出、工具调用与 generative UI
- 执行策略：默认 onDeviceOnly，云回退（PCC/Firebase）需显式 opt-in
- 会话 API 支持多会话、取消、token 计数、快照与压缩

## 适用场景

- 在 Flutter 应用中接入 iOS/Android/Windows 系统自带 AI 模型
- 需要在设备端完成推理、不随应用分发模型权重的场景
- 用结构化 JSON 输出和工具调用构建设备端智能功能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A Flutter API for zero-bundled-model AI: Android Gemini Nano/Firebase AI Logic,
> L17: **This package uses OS-managed models through native APIs, with no app-bundled model checkpoint.**
> L155: flutter pub add flutter_local_ai

## 星数曲线

```mermaid
xychart-beta
    title "kekko7072/flutter_local_ai 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-26"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-27 52 → 2026-12-26 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6686bfcc98d9` · [字段定义](../../DATASET.md)*
