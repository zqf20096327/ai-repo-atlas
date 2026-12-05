# Lebbitheplow/open-game-master

⭐ 105 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Lebbitheplow/open-game-master) · [官网](https://opengamemaster.com) · 个人维护

**本机运行的 AI 5e 桌游主持人：多人跑团与规则引擎**

在本地机器上运行多人（或单人）5e（SRD 5.1）跑团服务器：AI 旁白者可选本地模型、OpenAI 兼容 API 或 CLI agent 订阅，负责叙事与扮演 NPC；后端约五十个引擎强制执行 5e 规则——骰子、生命值、法术位、状态等数值由服务端计算并钳制，模型只能通过服务端验证的工具改变状态。包含隐藏故事弧、战争迷雾地图、角色卡、语音聊天、TTS、加密 SQLite 存储与人 GM 模式。通过 git clone + npm 或 Docker 部署；本地模型要求至少 16 GB 显存与 64K 上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 旁白者可插拔：本地模型（llama.cpp/Ollama/LM Studio/vLLM）、API key 或 CLI agent（Codex/Grok Build/Claude Code 等）
- 服务端规则引擎强制执行 5e 数值，模型仅经验证工具改状态
- 隐藏故事弧、滚动摘要记忆与程序生成迷雾战争地图
- 实时多人跑团（SSE）、语音聊天、数字与蓝牙实体骰

## 适用场景

- 和朋友远程或局域网组队跑 5e 团，由 AI 当 GM
- 本地模型驱动、数据不出机器的隐私跑团
- 人类 GM 主持时用 App 管角色卡、骰子与地图
- 用已有的 ChatGPT Plus/SuperGrok 订阅零 API key 跑团

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: **Open Game Master** runs multiplayer (and solo) 5e
> L23: campaigns with an AI Game Master, on your own machine. The narrator is whichever
> L30: players and the GM. **The narrator never owns the numbers**: dice, hit points, spell slots, conditions, and the dea

## 星数曲线

```mermaid
xychart-beta
    title "Lebbitheplow/open-game-master 星数(近 10 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 83 --> 107
    line [85, 86, 88, 89, 91, 95, 101, 103, 104, 105]
```

2026-11-16 85 → 2026-12-05 105（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `331940b6d13f` · [字段定义](../../DATASET.md)*
