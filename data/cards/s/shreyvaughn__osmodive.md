# shreyvaughn/osmodive

⭐ 121 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/shreyvaughn/osmodive) · [官网](https://dive.osmosync.com) · 个人维护

**macOS 语音操控电脑代理：说话即可代替点击输入**

开源的 macOS 语音控制 computer-use 代理：按住右 Option 说话（或免提模式），AI 代替用户点击、输入、滚动。默认通过 macOS Accessibility 读取控件名称，仅在名称不足时按需请求截图，简单命令无需 AI 调用。AI 后端可选 Claude 订阅、ChatGPT 订阅（Codex CLI）、本地模型（Ollama/LM Studio）或任意 OpenAI 格式 API；语音默认本地转写，Apple silicon 可安装 NVIDIA Parakeet。标注为 Early version，安装需 Xcode/Swift 6.2 并授予辅助功能等权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音控制点击/输入/滚动，支持免提与并行多个请求
- 四种 AI 后端：Claude/ChatGPT 订阅、本地模型、OpenAI 格式 API key
- 经 macOS Accessibility 按名称操作控件，按需才请求截图
- 默认本地语音转写，可选 Gemini Live/ElevenLabs/OpenAI Realtime

## 适用场景

- 用语音代替键盘鼠标操作 Mac 应用
- 手部不便时通过语音完成日常电脑任务
- 订阅计划内驱动 computer-use 代理而不额外付费

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for
> L15: - **Fast:** simple commands run with no AI call at all.
> L20: > **Early version.** It clicks and types for you, and it can make mistakes. Text on a web page could also try to mi

## 星数曲线

```mermaid
xychart-beta
    title "shreyvaughn/osmodive 星数(近 10 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 10 --> 131
    line [20, 46, 73, 95, 98, 104, 108, 113, 117, 121]
```

2026-12-20 20 → 2026-12-30 121（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7ab422d44b94` · [字段定义](../../DATASET.md)*
