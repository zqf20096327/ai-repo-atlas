# reveler-hub/Quill-and-Dice

⭐ 8 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/reveler-hub/Quill-and-Dice) · 个人维护

**AI 当 GM 的终端单人 RPG：骰子和数值由程序负责**

在终端运行的单人奇幻桌面角色扮演游戏，面向新手玩家。AI（Claude、Gemini 或本地模型）担任 Game Master 讲述故事，但游戏程序本身执行所有骰子投掷与数值计算（攻击、伤害、HP、法术位、金币、XP），GM 只能通过受限制的动作集请求判定，避免 AI 篡改数字。规则基于免费的 SRD 5.2.1，提供五个预制英雄、自动存档、多语言叙事与费用控制机制。通过 uv 或 git 源码安装，支持 Claude CLI/API、Gemini API key 及 Ollama/LM Studio/llama.cpp 本地后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 只叙述故事，所有骰子投掷与数值计算由本地程序执行
- 支持 Claude（CLI 登录或 API key）、Gemini API 与本地模型三种 GM 后端，可用 /switchgm 切换
- GM 沙箱化：只能调用游戏动作，无文件、shell 或网络访问
- 无 GM 时仍可离线运行，/roll /check 等命令照常工作

## 适用场景

- 一个人随时开玩 D&D 5e 风格冒险，无需组队和找 GM
- 新手通过游玩学习五版规则
- 用本地模型离线免费地玩 AI 叙事 RPG
- 用非英语母语进行文字冒险（GM 按你的语言叙事）

## 场景标签

 · 领域:游戏/AI 叙事娱乐

## 证据(README 行号)

> L8: A single-player fantasy roleplaying game in your terminal, made for new players but also welcomes experienced player
> L35: At a real table you trust the GM not to fudge the dice. Here the GM is an AI, and an AI can get numbers wrong or
> L38: - **The game does every roll and every sum**, on your computer: attacks, damage, HP, spell slots, gold, XP and

## 星数曲线

```mermaid
xychart-beta
    title "reveler-hub/Quill-and-Dice 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 6, 7, 8, 8]
```

2026-12-05 3 → 2026-12-31 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bf942d435d3a` · [字段定义](../../DATASET.md)*
