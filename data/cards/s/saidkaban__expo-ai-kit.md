# saidkaban/expo-ai-kit

⭐ 100 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/saidkaban/expo-ai-kit) · [官网](https://expo-ai-kit.dev) · 个人维护

**给 Expo/React Native 开发者的设备端 AI 能力库**

面向 Expo 与 React Native 应用的设备端 AI 库，统一 TypeScript API 封装四类能力：本地 LLM 文本生成（含流式、JSON 输出、函数调用）、语音转写、视觉（背景移除/图像标注/OCR/人脸检测）与嵌入向量检索。iOS 走 Apple Foundation Models、Speech、Vision，Android 走 ML Kit、MediaPipe、LiteRT-LM（可下载 Gemma 等模型）。所有功能按选项 opt-in，未启用的原生代码、模型与权限不进入构建；需 Expo SDK 54+ 与原生构建，不支持 Expo Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 TypeScript API 覆盖 iOS 与 Android 两平台的 LLM、语音、视觉、嵌入能力
- 全功能设备端推理，无 API key、无云依赖、零运行时 JS 依赖
- 构建选项按需裁剪，未启用功能的原生代码与权限不进入应用
- 提供 Vercel AI SDK provider 与面向编码 agent 的 llms.txt 文档索引

## 适用场景

- 在移动应用里做离线、隐私优先的本地文本生成与流式输出
- 不需要云服务的移动端语音转写与 OCR/人脸检测
- 在手机上做嵌入向量检索与语义搜索

## 场景标签

`语义搜索` `语音识别` `OCR` `人脸识别` · 领域:知识与检索

## 证据(README 行号)

> L8: **On-device AI for React Native.** Local LLM, speech-to-text, vision, and embeddings for Expo
> L16: - **One TypeScript API for both platforms.** Apple Foundation Models, Speech, and Vision on iOS;
> L38: Requires Expo SDK 54+ (or compatible Expo modules in an existing React Native app) and a

## 星数曲线

```mermaid
xychart-beta
    title "saidkaban/expo-ai-kit 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 93 --> 101
    line [94, 95, 96, 97, 98, 99, 100, 100]
```

2026-12-03 94 → 2027-01-01 100（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `90fda9bcec54` · [字段定义](../../DATASET.md)*
