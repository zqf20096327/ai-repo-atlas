# gvbytes/BlueSki

⭐ 74 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gvbytes/BlueSki) · [官网](https://blueski.gvbytes.com) · 个人维护

**macOS/Windows 原生语音桌面助手：说话即可操控电脑**

以 Swift 和 Rust 编写的原生桌面助手，常驻屏幕顶部小圆点，按住快捷键语音或输入指令来控制电脑：本地命令直接执行（打开应用、滚动、窗口排列、音量等），复杂任务结合 ScreenCaptureKit 屏幕帧、密钥/提示注入遮蔽与两级安全检查。接入订阅 CLI（Codex/Antigravity/Claude Code）、API 密钥（Gemini/OpenAI/OpenRouter）与本地模型（Ollama/LM Studio/vLLM/Apple Intelligence）作为'大脑'。内置 15 工具 Rust MCP 服务器、本地语音识别、四种执行模式。作者声明仅部分 provider 经过实测，部分未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生构建（AppKit/SwiftUI + Rust），无 Electron、运行无需 Python
- 订阅 CLI（Codex/Antigravity/Claude Code）与本地模型（Ollama/LM Studio/vLLM/Apple Intelligence）多种接入方式
- 四种执行模式：Drive/Background/Guide/Dry-run，含 Esc 双击紧急停止
- 15 工具 Rust MCP 服务器，本地语音（Apple Speech 或 Whisper）与本地视觉跟踪

## 适用场景

- 通过语音指令打开应用、排列窗口、控制音量播放
- 让 AI 代为移动光标、点击、输入来完成复杂操作
- 在本地模型下离线使用电脑助手，数据不出本机
- 通过 MCP 服务器让其他客户端检查窗口并执行操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Talk or type, and your computer does the work. A small native assistant for macOS (~9 MB, Swift and Rust) and Windo
> L20: Blueski is a native macOS app built on AppKit/SwiftUI, ScreenCaptureKit, Apple Vision, Accessibility APIs, and a 15
> L24: It sits under your notch (or top center) as a small orb. Hold **Option + Space**, say what you want, and let go. Si

## 星数曲线

```mermaid
xychart-beta
    title "gvbytes/BlueSki 星数(近 12 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 79
    line [21, 22, 24, 25, 26, 27, 42, 44, 46, 67, 71, 74]
```

2026-12-19 21 → 2027-01-01 74（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7d1f80c76ad9` · [字段定义](../../DATASET.md)*
