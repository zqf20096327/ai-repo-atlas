# rafaeljabbour/echo-direct

⭐ 5 · C · MIT · 推送 2026-12-28 · [GitHub](https://github.com/rafaeljabbour/echo-direct) · 个人维护

**让旧 Amazon Echo 绕过 Alexa 直连自选 AI 的语音助手固件**

将旧款 Amazon Echo 刷入替代固件，使其作为语音助手直接调用用户自选的 AI（Claude、Gemini、OpenAI、本地服务器如 Ollama/LM Studio）。机制：保留 Amazon 的麦克风处理与唤醒词引擎，通过名称路由不同 AI（"Alexa, smart ..."），Echo 自带设置页粘贴 API key 即可配置；闹钟、提醒、定时器仍在设备本地完成。支持 Home Assistant 与任意 MCP 服务器做家居控制，配备对话记忆。限制：需在 Linux PC 上手动解锁 Echo，部分型号需拆机焊接，存在永久损坏风险，已验证型号仅两款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按唤醒名称路由不同 AI：默认/"smart"/"local" 各对应不同服务
- Echo 自托管设置页，粘贴 API key 即时验证，无需 hub 与常驻 PC
- 保留 Amazon 麦克风阵列与唤醒词，可打断输出
- 支持 Home Assistant 与任意 MCP 服务器控制家居，闹钟/提醒本地完成

## 适用场景

- 把闲置的旧 Echo 变成自选大模型驱动的语音助手
- 不依赖 Alexa 云服务，在家居网络内做语音问答与自动化
- 同一台 Echo 按口令切换强模型/本地模型

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: **Turn an old Amazon Echo into a voice assistant that talks straight to the AI you choose: Claude, Gemini, OpenAI or
> L122:    speech to text                         OpenAI, Gemini, or a server of yours
> L133: **The brain** decides what to say and do: the AIs, the memory, the tools and the connections. That half is ours.

## 星数曲线

```mermaid
xychart-beta
    title "rafaeljabbour/echo-direct 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-27 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `38f5c2383777` · [字段定义](../../DATASET.md)*
