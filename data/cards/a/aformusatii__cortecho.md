# aformusatii/cortecho

⭐ 5 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/aformusatii/cortecho) · 个人维护

**为已 root 的 Echo Dot 提供 DIY AI 语音助手大脑**

Cortecho 是 echo-dot-assist（hassmic）配套的服务端：通过 ESPHome 原生 API 与已 root 的 Echo Dot 通信，将语音转文字（OpenAI 或 ElevenLabs，可按阶段任选），交由带工具与 MCP 连接器的 LLM agent 处理，再把文字转语音回传播放。支持多台 Echo 各自独立提示词与记忆、跟进追问、HTTP 播报接口、定时器、Echo 自身设置管理与语音控制，并提供 Web UI 与无硬件的假 Echo 开发模式。需 rooted 设备、同网段 Docker 主机与 OpenAI API key。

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

- 语音转文字与文字转语音可按阶段分别选择 OpenAI 或 ElevenLabs
- 带工具与 MCP 连接器（Gmail、Google Calendar、Home Assistant 等）的 LLM agent
- 一套实例可服务多台 Echo，各自独立的提示词、记忆与房间设置
- 提供 fake Echo 无硬件开发模式与 Web UI

## 适用场景

- 把闲置的 rooted Echo Dot 改造成不依赖 Amazon 云的本地语音助手
- 通过语音调用自定义脚本、HTTP 端点或 MCP 连接器完成动作
- 在家中多台 Echo 上设置各自独立的提示词与定时器

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **A brain for your Echo Dot.** A DIY AI voice assistant for a rooted Amazon
> L17: ESPHome native API to `hassmic` on the device, turns speech into text (OpenAI
> L57: - **Wake word to spoken answer**: "Computer, what time is it?" → transcript →

## 星数曲线

```mermaid
xychart-beta
    title "aformusatii/cortecho 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-20", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-07 3 → 2026-12-29 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2ebd498d602d` · [字段定义](../../DATASET.md)*
