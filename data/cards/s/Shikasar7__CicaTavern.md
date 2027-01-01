# Shikasar7/CicaTavern

⭐ 179 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Shikasar7/CicaTavern) · [官网](https://github.com/Shikasar7/CicaTavern/releases/latest) · 个人维护 · 中文 README

**面向角色扮演玩家的 Agent 式酒馆客户端，兼容 SillyTavern 角色卡**

CicaTavern 是一个 AI 角色扮演应用，将 LLM 对话包装成视觉小说、回合制战斗和模拟经营等玩法。角色卡、世界书与预设放入固定前缀、每轮追加，以提高长对话的缓存命中率；成败判定由本地程序计算，模型只负责叙述。应用内提供引导式角色卡创作向导（导出 PNG 可在 SillyTavern 使用）、创意工坊、配图与朗读、局域网多端同步；数据存于本地设备，模型走用户自备的 API。提供 Windows/Mac/Android 安装包，iOS 走 TestFlight。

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

- 兼容 SillyTavern 角色卡、世界书、预设、正则、MVU 与酒馆助手脚本
- 固定前缀 + 每轮追加，长对话缓存命中九成以上
- 引导式角色卡创作向导，导出 PNG 在 SillyTavern 中可用
- 三种玩法（文字、视觉小说、回合制战斗）在同一段对话中切换

## 适用场景

- 导入已有的 SillyTavern 角色卡，用视觉小说方式游玩
- 长对话角色扮演时降低 API 费用
- 在应用内引导式创建自己的角色卡并发布到工坊
- 局域网内电脑与手机接力玩同一存档

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L15: **An agent-style tavern for AI roleplay. Play your stories like a visual novel or an RPG. Free and open source.**
> L17: It works with the SillyTavern character cards, world books and presets you already use and with **your own model AP
> L163: 兼容 SillyTavern 的角色卡、世界书和预设，用**你自己的模型 API** 跑剧情，在 Windows、Mac、安卓和 iPhone 上都能玩。数据全部存在你自己的设备上。

## 星数曲线

```mermaid
xychart-beta
    title "Shikasar7/CicaTavern 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 116 --> 184
    line [121, 125, 128, 129, 138, 142, 147, 149, 150, 152, 153, 154, 155, 156, 158, 162, 163, 164, 165, 166, 168, 170, 175, 177, 179]
```

2026-12-03 121 → 2027-01-01 179（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b539096b468f` · [字段定义](../../DATASET.md)*
