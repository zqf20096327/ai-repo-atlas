# ayanokoji-kun-engr/Dasai-mochi-dextop-buddy

⭐ 10 · C++ · MIT · 推送 2026-06-01 · [GitHub](https://github.com/ayanokoji-kun-engr/Dasai-mochi-dextop-buddy) · [官网](https://zero-state-logic.github.io/Dasai-mochi-dextop-buddy/) · 个人维护

**给硬件爱好者的掌上 ESP32-C3 AI 语音聊天伴侣**

围绕 Waveshare ESP32-C3-Zero 构建的掌上机器人：按下触摸按钮说话，通过 INMP441 麦克风录音并经 WiFi 流式上传，语音转文字、语言模型与文字转语音均在用户所选服务商的服务器端完成，本地负责播放回复并驱动 OLED 表情动画（idle/listening/thinking/talking 四态）。用户自带 OpenAI、Groq、OpenRouter、Together 或 Gemini 的 API key，通过设备自建的 WiFi 配置页输入；支持电池供电、纯表情玩具模式，固件为单个 Arduino sketch，可浏览器免 IDE 烧录或用 PlatformIO/Arduino IDE 编译上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推送即说话的语音助手：录音上行、云端处理、扬声器播放回复
- 支持 OpenAI、Groq、OpenRouter、Together、Gemini，key 存于 ESP32 flash
- OLED 表情固件动画与纯 face-toy 模式
- 浏览器烧录（ESP Web Tools），自建 WiFi 配置页免 App 设置

## 适用场景

- DIY 一台能对话和做表情的桌面小机器人
- 给孩子或朋友做一个随身语音助手玩具体验
- 基于 Arduino sketch 修改引脚和表情做二次开发

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L64: Because the ESP32-C3 is a small single-core chip, the heavy lifting — speech-to-text,
> L41: Bring **OpenAI, Groq, OpenRouter, Together, or Gemini**. Paste your key, switch any time.
> L133: git clone https://github.com/YOUR-USERNAME/dasai-mochi-bot

## 星数曲线

```mermaid
xychart-beta
    title "ayanokoji-kun-engr/Dasai-mochi-dextop-buddy 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `40a08cce8eed` · [字段定义](../../DATASET.md)*
