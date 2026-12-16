# MacPaw/OpenAI

⭐ 2,972 · Swift · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MacPaw/OpenAI) · 组织维护

**为 Swift 开发者提供 OpenAI 公共 API 的社区 SDK**

由 MacPaw 维护的 Swift 社区实现，封装 OpenAI 公共 REST API 的类型与方法。通过 Swift Package Manager 集成到 Xcode 项目，支持 Responses API、Chat Completions、函数调用、图像生成/编辑/变体、语音合成与流式输出、音频转录与翻译等端点；提供 Swift Concurrency、Combine 与闭包三种调用方式及请求取消机制，可配置 host/basePath/超时等，并支持通过 .relaxed 解析接入其他 OpenAI 兼容 API 的提供方。需自备 OpenAI API token，客户端应用被建议经后端代理转发请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Responses、Chat Completions、函数调用、图像、语音合成、音频转录/翻译等 API 端点
- 支持 Swift Concurrency、Combine 与闭包三种调用风格及请求取消
- 可配置 host/basePath/port/customHeaders，支持 .relaxed 解析以使用 OpenAI 兼容 API 的提供方
- 通过 Swift Package Manager 集成

## 适用场景

- 在 iOS/macOS 应用中调用 OpenAI 的对话与图像生成接口
- 在 Swift 项目中实现语音合成与音频转录功能
- 接入支持 OpenAI 兼容 API 的其他提供方

## 场景标签

 · 领域:AI 应用开发工具/SDK

## 证据(README 行号)

> L9: This repository contains Swift community-maintained implementation over OpenAI public API.
> L64: ### Using the SDK for other providers except OpenAI
> L66: This SDK is more focused on working with OpenAI Platform, but also works with other providers that support OpenAI-c

## 星数曲线

```mermaid
xychart-beta
    title "MacPaw/OpenAI 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 2963 --> 2975
    line [2964, 2965, 2966, 2969, 2970, 2971, 2972, 2973, 2974, 2973, 2971, 2970, 2971, 2972]
```

2026-11-17 2,964 → 2026-12-16 2,972（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `840b2634d8b2` · [字段定义](../../DATASET.md)*
