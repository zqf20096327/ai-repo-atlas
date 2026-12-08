# heikeyangle-code/pi-android

⭐ 32 · Kotlin · MIT · 推送 2026-12-06 · [GitHub](https://github.com/heikeyangle-code/pi-android) · 个人维护 · 中文 README

**手机上的 AI Agent 客户端：离线聊天、本地 Linux 编码、硬件视频/GPU 创作引擎**

基于官方 Pi SDK（@earendil-works/pi-coding-agent 1.7.0）构建的第三方 Android 客户端，定位为手机端 AI agent。核心三块：日常聊天（离线 Markdown/MathJax/Mermaid 渲染、系统级分享入口、本地 JSONL 历史）；本地 Ubuntu 24.04 ARM64 Linux 环境（多标签 PTY 终端、文件查看器、词级 diff 代码编辑）；可选启用的 Android 原生媒体/GPU 引擎（Media3 硬件视频编辑、GPU WebView、AGSL 着色器、Shizuku Shell），默认关闭不占 prompt tokens。需自备模型账户或 API key。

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

- 内置 Ubuntu 24.04 ARM64 Linux 环境（Node.js/Git/ripgrep）供 agent 编辑代码与运行命令
- Media3 Transformer 硬件视频编辑与 SoC 硬件 H.264/HEVC 编码
- GPU WebView 渲染 HTML/Three.js/Canvas 动画并编码为 CFR MP4
- 兼容上游 Pi 扩展、skills、MCP 与 ~/.pi 布局

## 适用场景

- 用自己的 API key 或 OAuth 订阅在手机上进行离线 AI 聊天
- 让 AI agent 在手机本地 Linux 环境里读写代码并执行命令
- 用 AI 在手机上剪辑视频、做 LUT 调色、渲染代码动画
- 通过 Shizuku 执行 ADB/root 级设备命令

## 场景标签

`编码 Agent` `聊天机器人` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L4:  An AI agent on your phone — clean offline chat, local Linux coding, and hardware-accelerated media &amp; GPU creati
> L24: - **For everyday chat**: A clean, vendor-neutral mobile chat app with your own model accounts or API keys, offline 
> L26: - **When you want AI to edit videos, render code animations, or drive a real browser**: An opt-in **Android-Native 

## 星数曲线

```mermaid
xychart-beta
    title "heikeyangle-code/pi-android 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 16 --> 33
    line [17, 18, 20, 21, 22, 24, 25, 26, 30, 31, 32, 32]
```

2026-11-08 17 → 2026-12-08 32（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2cbcbdde9920` · [字段定义](../../DATASET.md)*
