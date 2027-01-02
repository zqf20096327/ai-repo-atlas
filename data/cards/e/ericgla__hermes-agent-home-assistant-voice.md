# ericgla/hermes-agent-home-assistant-voice

⭐ 16 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ericgla/hermes-agent-home-assistant-voice) · 个人维护

**把 Hermes Agent 接入 Home Assistant 语音助手对话**

一个 HACS 自定义集成，将 Hermes Agent 注册为 Home Assistant Assist 的对话代理：语音设备的转写文本经 API 发往 Hermes 网关，回复经 TTS 播报。提供流式播报、多轮上下文保持、房间位置注入、超时接管播报、自动化动作（ask）、网关健康传感器。需自备 Home Assistant 2025.8+ 与已开启 API 服务器的 Hermes 网关；唤醒词、STT、TTS 仍由 Home Assistant 管线承担，本集成不运行 Hermes 本体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回复流式传输到语音设备，支持逐句播报（如 Wyoming Piper）
- 多轮对话上下文保持与 "start over" 重置短语
- 自动化可通过 hermes_conversation.ask 动作向 Hermes 提问并取回完整回答
- 网关健康传感器：连接状态、就绪检查、断连平台计数

## 适用场景

- 用 Voice PE 语音卫星直接与自己的 Hermes Agent 对话
- 让家里的语音助手调用 Hermes 的工具、技能与长期记忆
- 在早晨自动化简报中向 Hermes 发消息并把回答推送到手机
- 简单灯光指令本地处理，复杂请求交给 Hermes

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: This integration lets you talk to your own Hermes Agent
> L49: The integration registers Hermes as an Assist conversation agent. Your satellite still uses

## 星数曲线

```mermaid
xychart-beta
    title "ericgla/hermes-agent-home-assistant-voice 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 14, 15, 16, 16]
```

2026-12-04 10 → 2027-01-02 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `77829f9dc59d` · [字段定义](../../DATASET.md)*
