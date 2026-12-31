# AYproject/XIAO-Robot-Lab

⭐ 170 · Kotlin · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/AYproject/XIAO-Robot-Lab) · [官网](https://github.com/AYproject/XIAO-Robot-Lab#start) · 组织维护 · 中文 README

**把闲置 Android 手机变成会看会说的桌面机器人宠物**

Spark 是一个 Android 应用，将备用手机变成桌面宠物：本地人脸跟踪、表情交互、语音对话与摄像头识物，并可通过 BLE 连接 ESP32-S3 底盘实现挥手、移动等动作。动作可由内置命令匹配，或交给可选的 LLM 生成规划（应用侧做动作与参数校验，限 8 步）。纯手机即可运行（无需配对与 API key）；语音支持系统识别及 OpenAI/ElevenLabs/火山引擎 TTS；提供 APK 安装、参考机器人组装指南与 web flasher 刷固件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅凭 Android 8.0+ 手机即可运行，无需配对与 API key
- 通过 BLE 协议（20 字节 ASCII 帧）连接 ESP32-S3 底盘控制电机与机械臂
- LLM 动作规划带应用侧校验，限 8 步，STOP 指令不经模型直接下发
- 预设 OpenAI/Gemini/Groq/DeepSeek，支持 OpenAI 兼容端点与 Ollama

## 适用场景

- 给旧 Android 手机二次生命，做成桌面宠物
- 搭配 ESP32 底盘体验语音控制的机器人动作
- 无凭证先用离线规则与系统语音试用

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  Spark turns a spare Android phone into a desk pet — add an ESP32 to wave. Lightweight embodied AI using Bluetooth, 
> L49: |Open-ended chat and action planning|Select **Cloud LLM**, choose a provider, enter your key and check the model na
> L64: Say **“Give me a wave.”** The phone can match a built-in command or ask an LLM to propose a plan. Android checks ea

## 星数曲线

```mermaid
xychart-beta
    title "AYproject/XIAO-Robot-Lab 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 159 --> 171
    line [160, 170]
```

2026-12-30 160 → 2026-12-31 170（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a153a8ed201e` · [字段定义](../../DATASET.md)*
