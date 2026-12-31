# duowaveai/duowave

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/duowaveai/duowave) · [官网](https://duowave.ai) · 组织维护 · 中文 README

**自托管个人语音 AI agent：在自己电脑上干活并接入编码 agent**

运行在本地计算机或家庭服务器上的开源主动式语音 AI agent（Apache-2.0）。用户说或打字下需求，任务在后台执行并在完成时通知；内置 agent 在隔离 Linux 环境中规划步骤、打开网页；可把 Claude Code、Codex CLI 等编码 agent 汇聚到一处，按分支分派任务；支持按需生成小应用、ScreenWave 屏幕操控（Beta）、MCP 服务器作为工具接入、记忆管理。限制：内置 agent 目前仅支持 Mac，Windows/Linux 的 ScreenWave 需要 NVIDIA 显卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主动式语音交互：说 let's talk 即持续倾听，可随时打断并从原步骤续接
- 多模型后端：自带 key 的云 AI 或本地 Ollama/LM Studio，随时切换
- 编码 agent 聚合：Claude Code、Codex CLI、OpenCode、Factory Droid 各任务独立分支
- MCP 服务器转化为可用工具，逐个开关控制

## 适用场景

- 在自己的电脑或 NAS 上部署不依赖云端的个人助手
- 用语音分派和管理多个编码 agent 的任务
- 把邮件、日历、Home Assistant 等通过 MCP 接入语音控制
- 让 agent 定时生成每日待办与天气播报

## 场景标签

`语音 Agent` `AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6:  Free & open-source proactive voice AI agent. It lives on your own computer, not in someone's cloud.
> L30: - **Any AI.** Claude, ChatGPT, Gemini, DeepSeek, Mistral, Groq or OpenRouter with your own key, or a model on your
> L40: - **Works with the apps you already use.** Any MCP server becomes a tool of the AI you chose: mail, a calendar,

## 星数曲线

```mermaid
xychart-beta
    title "duowaveai/duowave 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 16
    line [7, 9, 10, 11, 12, 13, 15, 15]
```

2026-12-02 7 → 2026-12-31 15（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2babbcfcff10` · [字段定义](../../DATASET.md)*
