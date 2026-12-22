# uday8373/expo-app-functions

⭐ 5 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/uday8373/expo-app-functions) · [官网](https://www.npmjs.com/package/expo-app-functions) · 个人维护

**让 Expo/React Native 应用向 Gemini 等 Android AI agent 暴露类型化操作**

面向 Expo/React Native 开发者的 Android AppFunctions 桥接库：开发者用 TypeScript schema 声明应用可被调用的函数，config 插件在 prebuild 时生成 Kotlin 服务与注解声明，handler 由 schema 推断类型并在运行时校验。应用关闭时 agent 调用会以 headless JS 在后台启动 RN。依赖 Android 16+、Expo SDK 58+、New Architecture 与 development build，不支持 Expo Go。v0.1 实验阶段，部分路径尚待真机验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TypeScript schema 声明函数，prebuild 自动生成 Kotlin 服务
- handler 全类型化并做运行时校验
- 应用关闭时可后台 headless 启动 RN 处理调用
- CLI 支持 dry run 打印与 bare workflow 生成 Kotlin

## 适用场景

- 让 Gemini 通过语音指令调用应用内功能（如创建笔记）
- 为 React Native 应用接入 Android AppFunctions 生态
- 通过 adb 与 JS 自测验证已注册的函数

## 场景标签

 · 领域:移动开发/AI agent 集成

## 证据(README 行号)

> L3: **Let AI agents use your app.** Expose typed actions from your Expo / React Native app to Gemini and other Android A
> L7: - **Write TypeScript, not Kotlin.** Declare functions with a small schema; the config plugin generates the Kotlin se
> L21: AppFunctions is Android's on-device version of MCP. An app exposes functions with typed parameters and descriptions

## 星数曲线

```mermaid
xychart-beta
    title "uday8373/expo-app-functions 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-17", "2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-06 3 → 2026-12-22 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `49be6b7efcc5` · [字段定义](../../DATASET.md)*
