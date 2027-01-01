# Swih/pob-verdict

⭐ 6 · Lua · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Swih/pob-verdict) · [官网](https://github.com/Swih/pob-verdict/releases/latest) · 个人维护

**把 Claude/Codex 等 MCP 客户端接入本地 PoB，回答 PoE2 配装问题**

面向 Path of Exile 2 玩家的 MCP 服务器：将 Claude Code、Codex、Claude Desktop 等 MCP 客户端连接到玩家本地安装的 Path of Building (PoE2)，以自然语言询问配装、天赋树、宝石与 DPS。所有数值由本地 PoB 引擎计算，不重新实现；提供 32 个工具（读取构建、装备对比、生成交易站搜索链接、天赋规划、与顶级玩家对比等），并支持 PoB 自动更新检查。要求 Windows 10/11、Node.js 20+ 与已安装的 PoB；不联系官方账号或交易网站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 个 MCP 工具：读取构建、装备评级对比、交易搜索、天赋/respec 规划
- 所有数值由本地 Path of Building 引擎计算，README 声明不重新实现或猜测
- 支持 PoB 代码、pobb.in 链接、本地存档三种构建输入
- 无账号、无 POESESSID、无遥测，交易链接由用户自行打开

## 适用场景

- 用自然语言对比装备并保留抗性上限约束
- 生成针对自己构建的交易站加权搜索链接
- 规划天赋加点、respec 与升级路线
- 与同职业顶级玩家构建做差距分析

## 场景标签

 · 领域:游戏/工具

## 证据(README 行号)

> L5: **PoB Verdict connects Claude, Codex or any MCP client to your own Path of Building (PoE2).** Ask about your Path of
> L69: - An MCP client: Claude Code, Codex, Claude Desktop, or any other
> L178: 32 tools: read a build, explain any number, rate gear, compare items, make trade searches, rank uniques, affixes a

## 星数曲线

```mermaid
xychart-beta
    title "Swih/pob-verdict 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-20", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-14 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f29ed1445145` · [字段定义](../../DATASET.md)*
