# GijungKim/expo-local-llm

⭐ 17 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/GijungKim/expo-local-llm) · [官网](https://www.npmjs.com/package/expo-local-llm) · 个人维护

**React/Expo 开发者一行 hook 接入 iOS/Android 端侧 LLM 推理**

一个 Expo 原生模块，通过 useLocalLLM() hook 在 React Native 应用中调用 Apple Foundation Models（iOS 26+）与 Gemini Nano（Android）做端侧推理，支持流式输出、图片提示（最多 8 张本地图片）、带 schema 校验的结构化输出（generateObject，含自动/受限/校验三种路径）与工具调用。无云端回退、无需 API key、不打包模型权重，模型由 OS 管理或 downloadModel() 下载，就绪后可离线生成。需原生开发构建，不支持 Expo Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- useLocalLLM() 一个 hook 覆盖就绪检查、流式响应与取消
- generateObject() 结构化输出：iOS 原生受限解码，Android JS 校验加一次修复请求
- defineTool() 类型化工具调用，参数经 schema 约束
- getCapabilities()/getModelReadiness() 报告设备与模型支持状态

## 适用场景

- 在 Expo 应用中离线生成文本且不依赖云端 API
- 本地图片的描述或对比（如前后照片变更）
- 从模型输出提取 schema 校验的结构化数据
- 让模型调用应用内定义的工具查询本地数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **On-device AI for Expo apps, with one React hook.**
> L12: Inference runs on Apple Foundation Models (iOS 26+) or Gemini Nano (Android), with no cloud fallback, API key, or b
> L33: Use an existing Expo app and a native development build; **Expo Go is not supported**. Generation needs Apple Intel

## 星数曲线

```mermaid
xychart-beta
    title "GijungKim/expo-local-llm 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-29"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-30 16 → 2026-12-29 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3b6ed66917dc` · [字段定义](../../DATASET.md)*
