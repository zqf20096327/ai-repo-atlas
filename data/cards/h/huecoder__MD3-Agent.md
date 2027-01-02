# huecoder/MD3-Agent

⭐ 72 · Kotlin · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/huecoder/MD3-Agent) · 个人维护

**Android 开源 AI 助手应用：让模型通过辅助功能操作手机**

面向 Android 10+ 的开源 AI 助手应用，以 Kotlin/Jetpack Compose 编写。核心机制是通过辅助功能、Shizuku 或 root 让模型截图并操作手机，操作前可暂停等待用户确认；支持子代理并行工作、39 个内置工具（搜索、文件读写、Python、shell、提醒等）、MCP 服务器与 Skills 扩展、上下文压缩与工具权限控制。模型侧通过 ChatGPT 登录或 API key 接入 OpenAI、Anthropic、Gemini 及 OpenAI 兼容服务器。安装为 Releases 下载 APK，源码构建需 JDK 17、Rust 与 Android SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 accessibility/Shizuku/root 让模型截图并操作手机，支持暂停确认
- 39 个内置工具与子代理并行运行机制
- 支持 MCP 服务器、Skills、内置 Python 与 shell 访问
- 提供离线语音识别与助手悬浮层

## 适用场景

- 让 AI 代理代替我完成手机上的点击、输入等操作
- 在手机上并行运行多个各有独立上下文的子代理
- 接入自己的 OpenAI/Anthropic/Gemini API key 做移动端对话与文件处理

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Open-source AI assistant for Android.
> L29: - **Phone use**: lets models operate your phone with screenshots and pauses for user input, through accessibility, 
> L32: - **Models**: ChatGPT sign-in or API keys for OpenAI, Anthropic, Gemini, and OpenAI-compatible servers.

## 星数曲线

```mermaid
xychart-beta
    title "huecoder/MD3-Agent 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 38 --> 74
    line [41, 42, 44, 46, 47, 48, 49, 51, 53, 54, 55, 56, 58, 59, 62, 64, 69, 71, 71]
```

2026-12-04 41 → 2027-01-02 71（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b5d03bfc3eb6` · [字段定义](../../DATASET.md)*
