# mjqezdf/Risuai-Android

⭐ 3 · TypeScript · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/mjqezdf/Risuai-Android) · 个人维护

**RisuAI 聊天客户端的 Android 移植版：多 API 角色聊天**

上游 RisuAI（跨平台 AI 聊天客户端）的 fork，新增 Tauri 2 Android 移植：Rust 入口、打包管线、能力矩阵与移动端前端守卫。功能继承上游：多 API 接入、角色卡、世界书、插件、正则脚本、长期记忆（HypaMemoryV2/V3）、TTS、翻译、群聊与表情图。README 提供完整自建流程：Node/pnpm/Rust/JDK 17/Android SDK/NDK 环境下一键脚本构建并签名 APK；上游另提供 Docker Web 部署。上游仓库仍是桌面与 Web 版的功能开发主线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tauri 2 Android 移植：build-apk.sh/ps1 一键完成前端、Rust 交叉编译与 Gradle 打包
- 多 API 接入：OpenAI、Claude、Gemini、OpenRouter、AI Horde、Ollama、自定义端点等
- 角色卡、世界书、插件、正则脚本与 HypaMemoryV2/V3 长期记忆
- Gradle 工程按机器本地生成，不提交仓库

## 适用场景

- 在 Android 手机上运行 RisuAI 角色聊天客户端
- 自建并签名分发 Android APK
- 通过 Docker 在本地托管 RisuAI Web 版

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: much more. This repository is a **fork that adds a Tauri 2 Android port**.
> L16: > upstream bug fixes belong there. What lives here is the Android port: the
> L31: - **Multiple API providers**: OpenAI, Claude, Gemini, DeepInfra, OpenRouter,

## 星数曲线

```mermaid
xychart-beta
    title "mjqezdf/Risuai-Android 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `57f3479e9cea` · [字段定义](../../DATASET.md)*
