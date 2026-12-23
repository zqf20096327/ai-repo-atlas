# ankitjha67/JARVIS

⭐ 105 · Python · 推送 2026-12-22 · [GitHub](https://github.com/ankitjha67/JARVIS) · 个人维护

**运行在本地 Windows/macOS 的个人语音 AI 桌面助手**

全栈个人 AI 助手，完全运行在用户自己的机器上（Windows 10/11 与 Apple Silicon Mac beta）。它将请求路由到本地或云端 LLM，通过 81 个模块的 316 个经审计工具操作电脑，并提供语音或键盘控制的 HUD 界面。每次请求只发送模型可能需要的工具，简单命令跳过模型直接执行；新装带有 6 步引导式 onboarding，助手名称、唤醒词与品牌均可配置。技术栈为 Python + React + Kotlin。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 316 个经审计工具，覆盖文件、浏览器、通信、智能家居等 81 个模块
- 8 个 LLM 提供商开箱即用（LM Studio、Ollama、NVIDIA NIM、Anthropic、OpenAI、Gemini、OpenRouter、Groq）
- 隐私模式：Local Only / Hybrid / Cloud，可完全屏蔽云端
- 模型阶梯（4 层自动升级）与语音切换模型、流式输出

## 适用场景

- 用语音在桌面端完成待办、天气、消息、日历等日常事务
- 在纯本地模式下用本地 LLM 管理个人数据
- 通过 Telegram 或局域网 Web 应用在手机上远程查询与操作
- 用语音唤醒词控制电脑上的应用、文件与媒体播放

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: JARVIS is a full-stack personal AI assistant that runs entirely on your own machine: Windows 10/11, and Apple Silic
> L98: - **8 LLM providers** out of the box: LM Studio, Ollama, NVIDIA NIM, Anthropic, OpenAI, Google Gemini, OpenRouter, 

## 星数曲线

```mermaid
xychart-beta
    title "ankitjha67/JARVIS 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 114
    line [11, 28, 45, 49, 52, 66, 72, 78, 83, 87, 88, 89, 91, 93, 94, 95, 96, 100, 102, 103, 105, 105]
```

2026-11-24 11 → 2026-12-23 105（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dd6211e7916b` · [字段定义](../../DATASET.md)*
