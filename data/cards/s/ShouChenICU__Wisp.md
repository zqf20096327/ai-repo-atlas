# ShouChenICU/Wisp

⭐ 26 · C++ · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/ShouChenICU/Wisp) · 个人维护 · 中文 README

**ESP32 掌上 Agent：按语音需求动态生成并安装 Lua 应用**

运行在 ESP32-S3 上的手持个人 Agent：可对话、具持久记忆与提醒，核心机制是自定义 Lua 应用框架——用户提出需求后，Agent 在设备端生成界面与逻辑、安装并打开场景，全程无需重新编译或连接电脑。支持 OpenAI 兼容的聊天/ASR/TTS 服务（可自托管，如 speech.cpp、Ollama、llama.cpp），通过工具调用操作设备（场景、网络、脚本、设置、MCP）。需烧录固件到指定开发板，或用 PC 模拟器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按需生成 Lua 场景应用，设备端完成创建/修改/安装，无需重编译
- OpenAI 兼容聊天、ASR、TTS 可分别配置并可自托管（speech.cpp 推荐）
- 沙箱化 Lua 5.5 场景：内存/时间受限，仅可访问声明的 HTTPS 主机
- LAN 管理控制台、write-only API key、敏感操作设备端确认

## 适用场景

- 对话式让设备生成番茄钟、时钟、2048 等小应用
- 本地语音助手：离线设备上识别、对话、播报与提醒
- 自托管语音与聊天模型，搭建不依赖云端的掌上 Agent

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: Wisp is your personal handheld agent. It can chat with you, has a memory of its own and, most importantly, can crea
> L23: - **Choose your models**: OpenAI-compatible chat, ASR and TTS, with switchable profiles, vision for models that see
> L135: |🤖 **Agent**|Works with any OpenAI-compatible model, with the whole device as its toolbox. It creates, edits, inst

## 星数曲线

```mermaid
xychart-beta
    title "ShouChenICU/Wisp 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-12-19"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-20 25 → 2026-12-19 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b2ee846acd2a` · [字段定义](../../DATASET.md)*
