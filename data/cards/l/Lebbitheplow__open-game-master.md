# Lebbitheplow/open-game-master

⭐ 95 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Lebbitheplow/open-game-master) · [官网](https://opengamemaster.com) · 个人维护

**本地运行的 AI 5e 跑团应用：模型当 GM，服务器算规则**

在自己机器上运行多人（或单人）5e 战役的服务器与桌面/安卓应用，AI Game Master 负责叙事，后端五十余个引擎强制执行 5e SRD 5.1 规则——骰点、生命值、法术位、状态与死亡轨道全部由服务器计算并钳制，模型只能通过经过校验的服务器工具改动游戏状态。支持本地模型（需至少 16GB 显存、64K 上下文）、OpenAI 兼容 API 或已有订阅的 CLI agent 作为叙事者；含隐藏故事弧、程序化雾战地图、语音聊天、加密本地 SQLite 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地模型、OpenAI 兼容 API 或 CLI agent 三类叙事者接入方式
- 服务器端 5e 规则引擎：先攻、法术位、状态表全部钳制并写审计日志
- 隐藏故事弧随章节推进更新，滚动摘要记忆
- 全本地 SQLite 加密存储，无云端账号、无遥测

## 适用场景

- 和朋友组队跑 5e 战役，AI 当 GM 而我带队伍
- 纯本地离线跑团，数据不出自己的机器
- 真人 GM 主持时用应用管角色卡、骰子和地图

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22: **Open Game Master** runs multiplayer (and solo) 5e
> L29: and narrator; a stack of server-side engines enforces the 5e rules for both the
> L30: players and the GM. **The narrator never owns the numbers**: dice, hit points, spell slots, conditions, and the dea

## 星数曲线

```mermaid
xychart-beta
    title "Lebbitheplow/open-game-master 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30"]
    y-axis "stars" 84 --> 96
    line [85, 86, 88, 89, 91, 95]
```

2026-11-16 85 → 2026-11-30 95（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2150449b6e86` · [字段定义](../../DATASET.md)*
