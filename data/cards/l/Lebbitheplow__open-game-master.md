# Lebbitheplow/open-game-master

⭐ 206 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Lebbitheplow/open-game-master) · [官网](https://opengamemaster.com) · 个人维护

**本地运行、AI 主持 5e 规则战役的多人跑团应用**

在自有机器上运行单人或多人的 5e（SRD 5.1）跑团服务：AI 担任游戏主持负责叙事与创意决策，服务端引擎负责骰子、生命值、法术位、状态与死亡轨道等数值并审计记录；叙述模型只能通过服务端校验的工具改动游戏状态。叙述者可选本地模型、API key 或 CLI agent 订阅，另提供战斗地图、角色构建、工作坊内容编辑、语音聊天与多人实时同步。需 Node 22+ 或 Docker 运行，本地模型至少 16 GB 显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端引擎强制执行 5e 规则，模型仅通过受校验的工具改动状态
- 叙述后端三选一：本地模型（llama.cpp/Ollama/LM Studio/vLLM）、OpenAI 兼容 API、CLI agent 订阅
- 本地 SQLite 加密存储，无云端账号、无遥测，含管理面板与可撤销审计日志
- 程序化战争迷雾地图、AI 队友、语音聊天与 Pixels 蓝牙骰子支持

## 适用场景

- 在本地跑一场完全由 AI 主持的 5e 战役
- 与朋友通过邀请码进行多人在线跑团
- 由人类 GM 主持，用应用管理角色卡、骰子与地图

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: **Open Game Master** runs multiplayer (and solo) 5e
> L18: campaigns with an AI Game Master, on your own machine. The narrator is whichever
> L24: and narrator; a stack of server-side engines enforces the 5e rules for both the
> L25: players and the GM. **The narrator never owns the numbers**: dice, hit points, spell slots, conditions, and the dea

## 星数曲线

```mermaid
xychart-beta
    title "Lebbitheplow/open-game-master 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 80 --> 217
    line [91, 95, 101, 103, 104, 105, 106, 108, 111, 113, 115, 117, 157, 168, 180, 186, 194, 198, 203, 204, 206, 206]
```

2026-11-29 91 → 2026-12-28 206（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `650e99892c35` · [字段定义](../../DATASET.md)*
