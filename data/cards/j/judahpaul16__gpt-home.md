# judahpaul16/gpt-home

⭐ 655 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/judahpaul16/gpt-home) · [官网](https://hub.docker.com/r/judahpaul/gpt-home) · 个人维护

**树莓派上的自托管语音家居助手，替代商业智能音箱**

基于 Raspberry Pi 构建的开源智能家居语音助手，提供天气、闹钟、提醒、日历（CalDAV）、音乐（Spotify）、灯光（Philips Hue）控制与翻译等语音交互功能。默认无需 API key，通过本机 ollama 服务运行 Llama 3.2 3B，配合免费 Google 语音识别与 gTTS；设置 LiteLLM API key 后可接入 100+ 托管模型。以 Docker Compose 部署六项服务，含 PostgreSQL+pgvector 持久记忆、nginx 路由及 web 设置界面，提供树莓派接线图与配件清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认本地运行 Llama 3.2 3B（ollama 服务），无需 API key
- LiteLLM 支持 100+ 模型服务商（OpenAI、Anthropic、Google、Cohere 等）
- 集成 Spotify、Philips Hue、OpenWeatherMap、CalDAV 日历等服务
- 支持 USB/3.5mm 麦克风与扬声器、多种显示屏与音频 HAT

## 适用场景

- 在树莓派上搭建自己的语音家居助手
- 用语音控制灯光、查询天气、设置闹钟提醒
- 离线/本地模型方式运行家庭助理而不用托管 API

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: ChatGPT at home! Basically a better Google Nest Hub or Amazon Alexa home assistant. Built on the Raspberry P iusing 
> L58: 2. ***Optional:*** No API key is needed. Out of the box GPT Home runs Llama 3.2 3B on the device through the `ollam

## 星数曲线

```mermaid
xychart-beta
    title "judahpaul16/gpt-home 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-26", "2026-12-29"]
    y-axis "stars" 653 --> 656
    line [654, 655, 655]
```

2026-11-30 654 → 2026-12-29 655（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `71b1b0472a90` · [字段定义](../../DATASET.md)*
