# ddxfish/sapphire

⭐ 341 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ddxfish/sapphire) · [官网](https://sapphireblue.dev/) · 个人维护

**自托管语音 AI 伴侣框架：可记人、可接设备与消息渠道**

以 Python 为主体、自托管运行的个人 AI 代理框架：内置 12 个人格模板，支持唤醒词、STT/TTS 与流式语音对话；记忆层提供语义向量检索与分层记忆图谱；通过插件系统接入 Discord、Telegram、邮件、日历、Home Assistant、Twilio 电话等渠道，并支持夜间目标调度、心跳模式与后台 agent。默认走本地模型，也可配置云 LLM。提供 Windows/Linux 图形安装器、源码安装与 Docker 镜像（Mac 仅 Docker）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音链路：唤醒词、STT/TTS、流式语音与免提对话（可用本地 Kokoro 或 ElevenLabs）
- 分层记忆引擎：语义向量检索、实体图谱、目标系统与夜间整理
- 插件商店与 MCP Server/Client，可让其他 AI 使用其工具
- Docker 镜像支持 amd64/arm64，另有 NVIDIA GPU 专用镜像

## 适用场景

- 搭建一个记得我作息、每天早上叫醒我的家庭 AI 助手
- 通过手机号/邮件/Discord 让 AI 替我收发消息和自动回复
- 用 Home Assistant 集成让语音控制家中灯光与温控
- 在树莓派/ESP32 卫星设备上部署分布式语音终端

## 场景标签

`AI 助手` `语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Sapphire is an agentic framework with voice that is customizable. Build your own AI persona that is a true smart hom
> L25: Hey I'm Chris, a solo dev with a burning passion for this project. Sapphire is an agentic framework exploring perso
> L80: - **Cloud LLM Support** (optional) - Claude, GPT, Gemini, Fireworks, or any OpenAI/Anthropic-compatible endpoint (O

## 星数曲线

```mermaid
xychart-beta
    title "ddxfish/sapphire 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 336 --> 344
    line [337, 338, 339, 340, 341, 342, 343, 341, 341]
```

2026-11-27 337 → 2026-12-26 341（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ef2f1dd88b98` · [字段定义](../../DATASET.md)*
