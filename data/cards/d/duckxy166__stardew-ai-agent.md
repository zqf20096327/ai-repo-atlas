# duckxy166/stardew-ai-agent

⭐ 37 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/duckxy166/stardew-ai-agent) · 个人维护

**让 AI 在星露谷物语里种田生活的 SMAPI 模组**

星露谷的 SMAPI 模组，在游戏内运行 MCP 服务器，让 Claude/GPT/Gemini 或本地模型接管农民角色：AI 读取游戏状态后从 73 个工具中选择动作，模组代为执行并回传结果，循环直至一天结束。支持分屏下最多三个 AI 同场共耕、跨日日记记忆、OBS 覆盖层与回放页面。需要星露谷 1.6+ 与 SMAPI 4.0+；每日每个 AI 消耗约 5 万至 30 万输入 token，API key 以明文存于 config.json。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 73 个游戏工具覆盖耕种、钓鱼、战斗、任务、剧情等
- 内置 MCP 服务器（http://localhost:8770/mcp），支持 MCP 应用或纯 HTTP 接入
- 最多三个 AI 分屏同场，各有独立金钱、作物与箱子
- 每日日记与跨日记忆，AI 时间冻结机制避免慢模型损失游戏时间

## 适用场景

- 看 AI 自己在农场种田社交并写日记
- 和 AI 一起分屏共耕一个农场
- 通过 Claude Code 或 Cursor 下达指令让它替你干活
- 用自己的 HTTP 脚本或直播覆盖层控制农民

## 场景标签

 · 领域:游戏/娱乐

## 证据(README 行号)

> L45: Stardew MCP lets an AI control a farmer in the game. The AI walks, farms, fishes, chats with villagers, makes deals
> L60:  This mod runs an MCP server *inside the game*, so outside AIs can connect and play.
> L104: - 🤖 **Plays most of the game.** 73 tools for farming, fishing, mining, combat, cooking, crafting, shopping,

## 星数曲线

```mermaid
xychart-beta
    title "duckxy166/stardew-ai-agent 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2027-01-01 37 → 2027-01-02 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f0d021316b1a` · [字段定义](../../DATASET.md)*
