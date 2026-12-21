# judahpaul16/gpt-home

⭐ 654 · Python · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/judahpaul16/gpt-home) · [官网](https://hub.docker.com/r/judahpaul/gpt-home) · 个人维护

**在树莓派上自建语音智能家居助手，替代商业产品**

部署在 Raspberry Pi 上的自托管家庭助手：通过 LiteLLM 接入 100+ LLM 提供商，使用 LangGraph 编排、LangMem 实现持久记忆，提供语音交互、天气、闹钟、提醒、日历（CalDAV）、待办、翻译、音乐播放、灯光控制（Philips Hue、Spotify）等功能，并支持显示屏与 USB/3.5mm 音频设备。通过 setup.sh 脚本或 docker compose 部署，含六个服务（PostgreSQL+pgvector、后端、前端、nginx 等）。GPL v3.0 许可，需自备 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 LiteLLM 接入 100+ LLM 提供商（OpenAI、Anthropic、Google、Cohere 等）
- 支持语音交互、闹钟、提醒、日历、天气、灯光与音乐控制
- LangMem 持久记忆与 pgvector 存储
- 提供 Wi-Fi 配置脚本、接线图与硬件零件清单

## 适用场景

- 在树莓派上搭建可语音对话的家庭助手
- 用自然语言控制 Hue 灯光和 Spotify 音乐
- 自托管替代商业智能音箱的闹钟/提醒/日历功能

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: ChatGPT at home! Basically a better Google Nest Hub or Amazon Alexa home assistant. Built on the Raspberry P iusing 
> L58: 2. ***Required:*** Set your API key. Copy the example config and add your key. GPT Home uses **LiteLLM** which supp

## 星数曲线

```mermaid
xychart-beta
    title "judahpaul16/gpt-home 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 653 --> 655
    line [654, 654]
```

2026-11-22 654 → 2026-12-21 654（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dbe53dcae0db` · [字段定义](../../DATASET.md)*
