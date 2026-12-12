# khangdh0202/SillyTavern-CharacterStats

⭐ 3 · JavaScript · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/khangdh0202/SillyTavern-CharacterStats) · 个人维护

**为 SillyTavern 角色提供动态状态表的扩展**

一个 SillyTavern 第三方扩展，为每个角色、NPC 与用户生成持久化的游戏式状态表（属性、技能、物品、效果、关系、故事时钟）。AI 每轮回复前读取当前状态，并通过带校验的文本协议写回变更；无效修改被拒绝并回教给模型。支持快照回滚、事件卡片、审计日志、按回合/游戏分钟过期的状态效果，提供 10 种题材预设与 AI 起草角色表的可选功能。要求 SillyTavern 1.18.0+，数据全部保存在本地聊天文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 每轮读写状态，带校验协议拒绝无效变更并反馈给模型
- 快照与回滚：swipe 或删除消息时世界状态随剧情回退
- 状态效果按回合或游戏内时间自动过期与堆叠
- 兼容任意 chat completion 来源，支持原生 tool calling 与文本回退

## 适用场景

- 在 SillyTavern 角色扮演中跟踪金币、物品与状态效果的数值
- 让长篇互动故事中的角色属性与关系随剧情持续演化
- 回滚到任意剧情节点并恢复对应的世界状态
- 为跑团、生存、恋爱模拟等不同题材套用内置预设

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: **Character State** turns SillyTavern characters into living game entities. Every character gets a persistent, evol
> L28: - **AI-driven updates** — the AI receives the current state every turn and writes changes back using a strict, vali
> L44: - **Works with every model.** A text protocol any LLM can follow; native tool calling is used automatically when th

## 星数曲线

```mermaid
xychart-beta
    title "khangdh0202/SillyTavern-CharacterStats 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `546e907f36f5` · [字段定义](../../DATASET.md)*
