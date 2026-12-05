# lifan-builds/poe2brain

⭐ 213 · Python · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 PoE2 玩家与 AI 助手提供 0.5.5 版游戏数据与计算的 MCP/CLI 工具引擎**

面向 Path of Exile 2 (0.5.5) 的 Python 3.12+ 引擎，向 AI 助手（Claude Code、Cursor、Codex 等）与玩家提供 57 个 MCP 工具与 JSON CLI 命令。内部包含离线 SQLite + FTS5 数据库（GGG 关键词条目、补丁规则、宝石/基底数据）、无头 LuaJIT PathOfBuilding-PoE2 守护进程用于 DPS/EHP 计算、官方 trade2 价格查询、制作概率求解器与 loot filter 编译器。通过 GGG OAuth 获取数据，不使用 POESESSID；Windows 无需 C 编译器。以 GPL-3.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 57 个 MCP 工具与 1:1 JSON CLI 命令，接入 AI 助手
- 无头 LuaJIT PathOfBuilding-PoE2 守护进程，支持多槽位构筑与 what-if 沙盒
- 离线 SQLite + FTS5 数据库：769 条 GGG 关键词条目、1,711 个宝石、3,219 个基底，含 zh-CN/zh-TW 别名
- 7-trap 0.5.5 loot filter 编译器与 Filter Doctor 校验，支持中英文语音提示

## 适用场景

- 让 Claude Code/Cursor 等助手读取 PoE2 0.5.5 数据并计算构筑数值
- 查询离线或 live 价格做交易升级排序与搬砖扫描
- 计算制作概率（p50/p80/p95 Monte Carlo）与成本规划
- 生成并校验适用于 0.5.5 的 loot filter 规则

## 场景标签

 · 领域:游戏/数据工具

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **57 MCP tools** (`poe2brain-mc
> L99:     A["AI Agents & Players<br/>Claude Code · Cursor · Antigravity · Codex · Devin · Terminal"]

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 32 --> 229
    line [48, 91, 121, 151, 173, 192, 213]
```

2026-11-28 48 → 2026-12-05 213（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `85527ed990cc` · [字段定义](../../DATASET.md)*
