# heikeyangle-code/pi-android

⭐ 45 · Kotlin · MIT · 推送 2026-12-17 · [GitHub](https://github.com/heikeyangle-code/pi-android) · 个人维护 · 中文 README

**基于 Pi SDK 的安卓 AI Agent：离线聊天、本地 Linux 编码与硬件视频渲染**

第三方安卓客户端，直接运行官方 @earendil-works/pi-coding-agent 1.8.0 SDK。核心能力分三块：自带 OpenAI/Anthropic/Gemini 兼容网关接入的聊天界面（离线渲染 Markdown/MathJax/Mermaid，本地 JSONL 历史）；内置 Ubuntu 24.04 ARM64 Linux 环境与多标签 PTY 终端供编码与文件操作；可选启用的原生媒体/GPU 引擎，通过 Media3 硬件编码、GPU WebView、AGSL 着色器与 Shizuku 执行视频合成、网页渲染与设备命令。不捆绑子代理与内建搜索，向上游 Pi 扩展、技能与 MCP 完全兼容。提供 APK 下载，要求 Android 8.0+ arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接运行官方 Pi SDK，兼容上游扩展、技能、主题与 MCP
- 内置 Ubuntu 24.04 ARM64 Linux 环境 + 多标签 PTY 终端
- Media3 Transformer 硬件视频编码与 GPU WebView/AGSL 着色器渲染（默认关闭，0 prompt tokens）
- 支持 OAuth 订阅、自有 API key 或自托管 OpenAI/Anthropic/Gemini 兼容网关

## 适用场景

- 在手机上用自有模型账号离线阅读和渲染 AI 对话
- 让 agent 在手机本地 Linux 环境中检查与编辑代码文件
- 用 SoC 硬件编码在手机端合成和渲染视频

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L4:  An AI agent on your phone — clean offline chat, local Linux coding, and hardware-accelerated media &amp; GPU creati
> L26: - **When you want AI to edit videos, render code animations, or drive a real browser**: An opt-in **Android-Native 

## 星数曲线

```mermaid
xychart-beta
    title "heikeyangle-code/pi-android 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 20 --> 47
    line [22, 24, 25, 26, 30, 31, 32, 34, 37, 38, 40, 41, 40, 43, 45]
```

2026-11-19 22 → 2026-12-18 45（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `acea5e437d94` · [字段定义](../../DATASET.md)*
