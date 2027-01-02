# shreyvaughn/osmodive

⭐ 128 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shreyvaughn/osmodive) · [官网](https://dive.osmosync.com) · 个人维护

**macOS 语音控制的计算机操作 agent，免费开源替代 Skydive**

面向 macOS 用户的语音控制 computer-use agent：按住快捷键说出指令，agent 通过 macOS Accessibility 读取控件名称并代替用户点击、输入、滚动，简单命令不调用 AI。支持四种后端：Claude 计划、ChatGPT 计划（Codex CLI）、本地模型（Ollama/LM Studio）或任意 OpenAI chat 格式 API key；语音默认在本机识别，可选接入 Gemini Live、ElevenLabs、OpenAI Realtime。定位为 OpenAI Skydive 的免费开源替代，提供 Windows 早期版本。需自行授权辅助功能等系统权限，官方标注为早期版本，可能出错。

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

- 语音驱动 AI 执行点击/输入/滚动，简单命令无需 AI 调用
- 四种后端可选：Claude 计划、ChatGPT 计划、本地模型、API key
- 默认本机语音识别，可选 Gemini Live/ElevenLabs/OpenAI Realtime
- 通过 macOS Accessibility 读取控件名，按需才请求屏幕截图

## 适用场景

- 语音操作 Mac 完成打开应用、滚动浏览等日常操作
- 无障碍场景下免手动控制电脑
- 利用已有 Claude/ChatGPT 订阅驱动桌面自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for
> L16: - **Names first, pictures only when needed:** it reads the names of buttons, fields and rows through macOS Accessib
> L59: |Choice|What you need|Cost|State|

## 星数曲线

```mermaid
xychart-beta
    title "shreyvaughn/osmodive 星数(近 12 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 136
    line [20, 46, 73, 95, 98, 104, 108, 113, 117, 121, 126, 126]
```

2026-12-20 20 → 2027-01-02 126（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `85fd12a84d0e` · [字段定义](../../DATASET.md)*
