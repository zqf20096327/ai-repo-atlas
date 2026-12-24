# MCERQUA/OpenVoiceUI

⭐ 90 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MCERQUA/OpenVoiceUI) · [官网](https://openvoiceui.com) · 个人维护

**自托管语音优先 AI 助手前端：接任意 LLM/TTS 与画布**

自托管的浏览器端语音优先 AI 助手前端，本身是 Flask 服务器加原生 JS 前端，位于 OpenClaw 代理网关之前，负责语音输入输出与界面呈现。Agent 可在对话中生成实时更新的 HTML 画布页面，配合 OS 风格桌面、Suno 音乐生成、图像生成与九家 TTS 提供商（含本地 Supertonic）。提供 npm CLI、Pinokio、Docker Compose 与 Linux 原生四种安装路径，多数路径依赖 Docker。LLM 提供商由网关侧配置，密钥与数据留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音交互：唤醒词、免提对话、打断，STT 支持 Web Speech/Deepgram/Groq Whisper/自建 Whisper 服务器
- 九家 TTS 提供商含本地免费 Supertonic 与语音克隆（Qwen3-TTS/ElevenLabs/Resemble）
- Agent 边对话边生成实时更新的 HTML 画布页面与 OS 风格桌面
- npm CLI 一键向导、Pinokio、Docker Compose 与 systemd 原生四种安装路径

## 适用场景

- 搭建本地语音对话助手并自由选择 LLM 与 TTS 提供商
- 让 Agent 在对话中生成仪表盘、报告等可交互网页
- 用语音生成音乐并内置播放管理
- 在自托管服务器上部署带认证的公开 AI 助手站点

## 场景标签

`AI 助手` `语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L19: OpenVoiceUI is the front end of a self-hosted AI agent. You talk to it in the browser; the agent
> L24: The agent itself runs in OpenClaw, an open-source agent gateway that
> L26: supplies tools, skills, memory and sub-agents. OpenVoiceUI is a Flask server plus a vanilla-JS

## 星数曲线

```mermaid
xychart-beta
    title "MCERQUA/OpenVoiceUI 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-24"]
    y-axis "stars" 86 --> 91
    line [87, 88, 89, 88, 87, 88, 89, 90, 90]
```

2026-11-25 87 → 2026-12-24 90（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8b644a75f4fd` · [字段定义](../../DATASET.md)*
