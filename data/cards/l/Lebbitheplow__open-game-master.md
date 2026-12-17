# Lebbitheplow/open-game-master

⭐ 115 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Lebbitheplow/open-game-master) · [官网](https://opengamemaster.com) · 个人维护

**本地运行的多人文桌面应用：AI 担任 5e 游戏主持人**

在用户自己的机器上运行多人（及单人）5e 战役桌面应用：AI 按选定后端生成叙事，服务器端引擎负责骰子、生命值、法术位、状态等 5e 规则计算与校验，模型只能通过服务器工具修改游戏状态。叙事后端可为本地模型（llama.cpp/Ollama/LM Studio/vLLM）、API key 或 CLI agent；另提供人类 GM 模式。支持战役管理、战斗地图、角色卡、语音聊天、工坊内容编辑与插件/扩展。需 Node 22+ 或 Docker 运行服务器，桌面与 Android 应用可自行托管世界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型/云端 API/CLI agent 三类叙事后端可选
- 服务器端引擎强制执行 5e 规则，模型不拥有数值
- 隐藏故事弧、战争迷雾战斗地图、AI 队友自动升级
- 本地加密 SQLite 存储，支持语音聊天与实体骰子

## 适用场景

- 与朋友在线跑团，让 AI 主持 5e 战役
- 在本地 GPU 上离线私密地进行 AI 跑团
- 由真人 GM 主持时用它管理角色卡、骰子与地图

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: **Open Game Master** runs multiplayer (and solo) 5e
> L30: players and the GM. **The narrator never owns the numbers**: dice, hit points, spell slots, conditions, and the dea
> L90:  A human-GM mode where a person narrates (usually over the voice chat) and the app keeps sheets, dice, maps and the

## 星数曲线

```mermaid
xychart-beta
    title "Lebbitheplow/open-game-master 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 84 --> 117
    line [86, 88, 89, 91, 95, 101, 103, 104, 105, 106, 108, 111, 113, 115]
```

2026-11-18 86 → 2026-12-17 115（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0b17eb6eaaa1` · [字段定义](../../DATASET.md)*
