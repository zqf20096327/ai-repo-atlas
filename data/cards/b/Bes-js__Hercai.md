# Bes-js/Hercai

⭐ 85 · Swift · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Bes-js/Hercai) · [官网](https://discord.gg/css) · 个人维护

**macOS 原生语音优先 AI 桌面助手，带灵动岛与 AI 光标**

用 Swift 6 + SwiftUI/AppKit 构建的 macOS 原生 AI 助手：语音唤醒、设备端 STT 与多引擎 TTS、1:1 口型同步桌面吉祥物、可停靠 MacBook 刘海区的灵动岛 HUD、多显示器 AI 光标。通过 Accessibility/DOM/OCR 四层桌面感知加按需 Set-of-Mark 截图实现 Observe→Reason→Act→Verify 自动化循环，接入 12 个隔离 AI 提供方（CLI 订阅、云 API、本地模型），支持 22 种语言界面与语音，提供权限审批模式、隐私黑名单、MCP 与 .hercai 技能包扩展。要求 macOS 15+ 与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Observe→Reason→Act→Verify 原生自动化循环，四层混合桌面感知
- 12 个隔离 AI 提供方：Codex/Claude Code/Antigravity CLI、云 API、Ollama/llama-server 本地模型
- 双模型路由：低延迟模型处理 UI 点击，前沿模型处理复杂视觉推理
- 22 种语言 UI/STT/TTS，本地离线语音模型（Qwen3-ASR、Whisper MLX、Kokoro、Piper）

## 适用场景

- 语音指挥助手代为操作 macOS 应用与浏览器任务
- 本地离线模型跑视觉 OCR 与语音识别，数据不出设备
- 密码管理器等敏感应用加入黑名单阻止 AI 捕获
- 用 .hercai 技能包定制自动化例程

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Open-source, native macOS voice &amp; desktop AI assistant
> L40: Hercai runs a native **Observe → Reason → Act → Verify** loop directly on macOS — combining zero-image Accessibilit
> L61: - **12 Isolated AI Providers + Warm Subscriptions + Dual-Model Router**

## 星数曲线

```mermaid
xychart-beta
    title "Bes-js/Hercai 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 83 --> 86
    line [84, 85, 85]
```

2026-12-28 84 → 2027-01-01 85（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `10f7dd3159fd` · [字段定义](../../DATASET.md)*
