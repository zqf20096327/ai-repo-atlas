# MCERQUA/OpenVoiceUI

⭐ 90 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MCERQUA/OpenVoiceUI) · [官网](https://openvoiceui.com) · 个人维护

**自托管语音优先 AI 助手前端：浏览器对话+实时画布**

OpenVoiceUI 是自托管 AI agent 的浏览器前端：用户以语音对话，agent 语音回答的同时在屏幕上呈现可交互的 HTML 画布页面（仪表盘、报告、完整 web 应用），并有 OS 风格桌面、音乐生成与管理后台。架构上它是一个 Flask 服务器加原生 JS 前端，置于 OpenClaw agent 网关之前，负责语音输入输出与界面；LLM 路由、工具与记忆由 OpenClaw 提供，也可通过网关插件接入其他 agent 后端。MIT 许可，自托管，支持 Docker、npm、Pinokio 与 Linux 原生安装。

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

- 语音对话：唤醒词、免提打断，STT 支持浏览器 Web Speech/Deepgram/Groq Whisper，TTS 接入九家提供商
- agent 对话中实时生成并更新 HTML 画布页面，配 OS 风格桌面与回收站
- 语音生成 Suno 音乐并内置播放器与播放列表
- 管理后台可编辑 agent 画像、工作区文件、插件与语音配置

## 适用场景

- 自托管一个语音优先的个人 AI 助手
- 让 agent 在对话中生成仪表盘、报告等交互页面
- 用语音生成音乐并管理播放列表
- 为多 TTS/STT 提供商配置语音管线与回退链

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: OpenVoiceUI is the front end of a self-hosted AI agent. You talk to it in the browser; the agent
> L26: supplies tools, skills, memory and sub-agents. OpenVoiceUI is a Flask server plus a vanilla-JS
> L30: Self-hosted and MIT licensed: your hardware, your keys, your data.

## 星数曲线

```mermaid
xychart-beta
    title "MCERQUA/OpenVoiceUI 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-30"]
    y-axis "stars" 86 --> 91
    line [89, 88, 87, 88, 89, 90, 90]
```

2026-12-01 89 → 2026-12-30 90（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e9653b18b0f2` · [字段定义](../../DATASET.md)*
