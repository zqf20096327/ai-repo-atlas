# khangdh0202/SillyTavern-DiceWeaver

⭐ 3 · JavaScript · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/khangdh0202/SillyTavern-DiceWeaver) · 个人维护

**SillyTavern 扩展：由 AI 触发、用真实 d20 骰子裁定结果**

面向 SillyTavern 角色扮演用户的扩展：AI 角色尝试冒险行动时，由扩展而非模型掷出真实 d20 骰子（crypto.getRandomValues），按属性修正值、难度等级、大成功/大失败规则生成游戏风格的结果卡片注入聊天。触发路径包括 <roll> 意图标签与 roll_dice 函数工具调用，且骰子数字不进入模型提示词以防模型编造结果。内置 Roll Hub 仪表盘（快速骰、统计、可搜索历史、重骰/撤销）、按角色卡配置规则，结果存于本地聊天存档。需 SillyTavern 1.18.0+，通过扩展面板安装 Git URL 或手动拷贝目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 骰子由扩展用 crypto.getRandomValues 掷出，模型只声明意图不产生结果
- 两种触发路径：<roll> 意图标签与 roll_dice 函数工具调用（自动选择）
- Roll Hub 仪表盘：快速骰、成功率/暴击统计、可搜索历史与 JSON 导出
- 按角色卡配置公式、DC 与触发规则，支持单人/群聊

## 适用场景

- 跑团风格角色扮演中让 AI 不会随意宣布成功
- 骰点结果需要可追溯、可重骰的长期故事
- 多人扮演中为不同角色卡配置不同骰子规则

## 场景标签

 · 领域:游戏/角色扮演工具

## 证据(README 行号)

> L11: **Dice Weaver** lets your AI characters attempt risky actions and resolve them with real d20-style dice — rolled by
> L43: - **Everything is local and per-chat.** Rolls live inside your chat save files. Nothing leaves your machine.
> L48: - SillyTavern **1.18.0+**

## 星数曲线

```mermaid
xychart-beta
    title "khangdh0202/SillyTavern-DiceWeaver 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cacae502ee45` · [字段定义](../../DATASET.md)*
