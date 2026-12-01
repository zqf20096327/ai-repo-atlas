# deseven/mod-pbc

⭐ 67 · C++ · Unlicense · 推送 2026-11-20 · [GitHub](https://github.com/deseven/mod-pbc) · 个人维护

**AzerothCore 机器人 LLM 人格模块：赋予玩家机器人角色记忆与关系**

基于 mod-playerbots 的 AzerothCore/CoA 模块，为游戏内机器人构建人格层：角色卡定义个性，机器人按可配置概率响应游戏事件，由角色卡、聊天历史、关系与实时上下文组装提示词后调用兼容 LLM API 并在游戏内发言。历史达到 token 上限时执行压缩，抽取带重要性评分的叙述式记忆；角色间及与玩家的关系按名字提及频次自动更新。战斗与移动逻辑不改动。支持 enUS/deDE/ruRU 多语言，可选内置 HTTP/WS 服务器提供 Web 管理界面与 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色卡+记忆+关系驱动的提示词构建，历史压缩为带重要性评分的叙述式记忆
- 响应聊天、拾取、决斗、升级、Boss 击杀等游戏事件
- 可选内置 HTTP/WS 服务器提供角色管理与外部集成 API
- 附带备份与调试辅助脚本（pbc_backup.sh/pbc_info.sh 等）

## 适用场景

- 带一群有性格的 althot 队友从零开荒体验角色扮演
- 为服务器机器人编写角色卡并持续培养关系剧情
- 通过 Web 界面查看和编辑机器人聊天历史与记忆

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: iCanHazAI
> L3: `mod-playerbots-characters` (or `mod-pbc` for short) is an AzerothCore & Conquest of Azeroth module built around mod
> L11: Characters react to in-game events (chat, item pickups, duels, level-ups, boss kills, quests) based on configurable

## 星数曲线

```mermaid
xychart-beta
    title "deseven/mod-pbc 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-26", "2026-12-01"]
    y-axis "stars" 62 --> 68
    line [63, 64, 63, 64, 65, 67, 67]
```

2026-10-29 63 → 2026-12-01 67（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `819ffddd069c` · [字段定义](../../DATASET.md)*
