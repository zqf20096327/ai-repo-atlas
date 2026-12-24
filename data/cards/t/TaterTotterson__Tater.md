# TaterTotterson/Tater

⭐ 50 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/TaterTotterson/Tater) · [官网](https://taterassistant.com) · 个人维护

**本地自托管的家用 AI 语音助手，替代云端语音助手**

本地优先的家庭 AI 助手：通过浏览器、手机应用（Little Spud，iOS/Android）或房间内的语音卫星设备进行语音对话、视觉、日程查询、自动化与智能家居控制。模型可在本机用 llama.cpp 运行，或连接 Ollama、LM Studio 等已有服务器；内置 Tater Dual 决策路由（约 108 MB，当前支持英语）决定直接回答或调用工具，支持音乐/图像/视频生成工具的按需下载。通过 Portals 连接 Discord、Home Assistant、HomeKit、IRC、Matrix、Telegram 等平台；提供 Mac 应用、Docker、Home Assistant 插件、树莓派固件等多种部署方式，采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先运行，支持 llama.cpp 本机推理或 Ollama/LM Studio 服务器连接
- 语音卫星固件覆盖 Voice PE、Satellite1、ESP32-S3-BOX-3、改装 Echo 等多种硬件
- Portals 集成 Discord/Home Assistant/HomeKit/IRC/Matrix/Telegram 等平台
- Tater Dual 决策路由与音乐/图像/视频生成工具按需下载

## 适用场景

- 在家庭内网自托管一个语音助手控制智能家居
- 用手机或浏览器与本地模型对话并查询日程
- 把闲置 Echo 设备刷固件接入本地助手
- 通过语音生成音乐、图片或短视频

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L12: **Tater is a local-first AI assistant for your home.** Ask what’s on your calendar, dim the lights, or create a son
> L14: Run a model on your computer with **llama.cpp** or connect to a server you already use, such as **Ollama** or **LM 
> L38: You can also connect Tater to Discord, Home Assistant, HomeKit, IRC, macOS, Matrix, Meshtastic, Telegram, and XBMC4

## 星数曲线

```mermaid
xychart-beta
    title "TaterTotterson/Tater 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-09", "2026-12-21", "2026-12-24"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-11-25 47 → 2026-12-24 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c29df0d9747e` · [字段定义](../../DATASET.md)*
