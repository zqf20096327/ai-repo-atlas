# shreyvaughn/osmodive

⭐ 126 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/shreyvaughn/osmodive) · [官网](https://dive.osmosync.com) · 个人维护

**语音控制的 macOS 电脑操作 agent，可用订阅计划或本地模型驱动**

面向 macOS 用户的语音控制计算机操作工具：按住右 Option 说话或开启免提模式，由 AI 执行点击、输入、滚动等操作。通过 macOS Accessibility API 读取控件名称，仅在必要时请求截图。模型后端可选 Claude 订阅（经 Claude Code）、ChatGPT 订阅（经 Codex CLI）、Ollama/LM Studio 本地模型或任意 OpenAI 格式 API key；语音识别默认本地处理，可接入 Gemini Live、ElevenLabs、OpenAI Realtime。需 macOS 13+ 与 Xcode 编译安装，声明为早期版本并提示保留'高风险步骤先询问'开关。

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

- 按住右 Option 语音指令控制 Mac，支持免提与并发请求
- 基于 macOS Accessibility 读取控件名称，截图按需请求
- 四种模型后端：Claude 订阅、ChatGPT 订阅、Ollama/LM Studio 本地、OpenAI 格式 API key
- 默认语音在本机处理，可选接入 Gemini Live/ElevenLabs/OpenAI Realtime

## 适用场景

- 不用手时用语音操作 Mac 完成点按、输入、滚动
- 利用已有的 Claude 或 ChatGPT 订阅驱动桌面自动化
- 在无网或隐私敏感场景用本地模型控制电脑

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for
> L16: - **Names first, pictures only when needed:** it reads the names of buttons, fields and rows through macOS Accessib

## 星数曲线

```mermaid
xychart-beta
    title "shreyvaughn/osmodive 星数(近 11 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 136
    line [20, 46, 73, 95, 98, 104, 108, 113, 117, 121, 126]
```

2026-12-20 20 → 2026-12-31 126（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b29a7891cd7a` · [字段定义](../../DATASET.md)*
