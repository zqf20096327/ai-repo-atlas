# AnubhavChaturvedi-GitHub/jarvis-ai-assistant

⭐ 416 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/AnubhavChaturvedi-GitHub/jarvis-ai-assistant) · [官网](https://www.youtube.com/@NetHyTech) · 个人维护

**Windows 语音助手：语音开应用、按键、设闹钟并出声回答**

面向 Windows 的 Python 语音助手，从 2024 年项目修复而来。核心机制分两层：一个无需安装的 HTML 单文件入门版（依赖 Chrome 语音识别）；完整版通过 Chrome 小窗把语音转文字，写入 input.txt 后由词规则匹配命令，再执行按键、打开应用与 175 个网站、保存闹钟等动作，并用系统自带语音回答。问题发送到用户自选的服务（groq/gemini/openrouter/ollama 或 OpenAI 格式地址），免费 key 有每日限额。Windows 自身的麦克风、摄像头、音量、亮度控制尚未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音→文字→词规则匹配→按键/开应用/设提醒的完整流程
- 支持 groq/gemini/openrouter/ollama 及任意 OpenAI 格式服务作后端
- 单文件 HTML 入门版，双击 Chrome 即可使用
- 天气用 Open-Meteo、图片用 Pollinations，均无需 key

## 适用场景

- 用语音打开应用、网站并控制浏览器按键
- 口头设置提醒和闹钟
- 向 AI 提问并让电脑出声回答
- 语音发 WhatsApp 消息（确认后才发送）

## 场景标签

`AI 助手` `语音 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Jarvis: Talk to your PC. A voice assistant in Python for Windows. You speak, it presses the keys and answers out lou
> L45: A whole assistant for Windows, in Python: it opens apps and 175 websites, presses keys and keeps your alarms.
> L55:  How it works: 1. You speak: A small Chrome window turns your voice into text. 2. It reads: The text goes to input.

## 星数曲线

```mermaid
xychart-beta
    title "AnubhavChaturvedi-GitHub/jarvis-ai-assistant 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 405 --> 417
    line [406, 408, 409, 410, 411, 412, 414, 415, 416, 416]
```

2026-12-04 406 → 2027-01-02 416（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f50809744098` · [字段定义](../../DATASET.md)*
