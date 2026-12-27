# lifan-builds/poe2brain

⭐ 430 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**为 PoE2 玩家与 AI 代理提供游戏数据计算与查询工具**

面向 Path of Exile 2 玩家与 AI 代理的情报引擎：以 Python 3.12+ 引擎提供 64 个 MCP 工具与 148 条 CLI 命令，底层为无头 LuaJIT PathOfBuilding-PoE2 守护进程、离线 SQLite+FTS5 数据库、trade2 价格接口、制造概率求解器与 loot filter 编译器。数据覆盖 921 条 GGG 关键词弹窗、158 张机制卡、1352 个宝石等。定位为通过 Claude Code、Cursor、Codex 等 AI 客户端接入使用，也可直接命令行操作；Windows 无需 C 编译器，不要求 POESESSID。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 64 个 MCP 工具与 148 条 CLI 命令，JSON-first 输出
- 无头 LuaJIT PoB2 守护进程，支持 DPS 审计与 what-if 沙盒
- 离线 SQLite + FTS5 数据库，含 EN/zh-CN/zh-TW 等多语言实体名
- 内置 22 题 75 检查的 PoE2Bench 离线基准与评分脚本

## 适用场景

- 让 AI 助手回答 PoE2 机制与数值问题
- 用 CLI 审计配装的可持续 Boss DPS 与升级瓶颈
- 对比购买与制造的期望成本
- 编译与校验 PoE2 loot filter

## 场景标签

 · 领域:游戏/数据工具

## 证据(README 行号)

> L1: poe2brain — Agent-Native Path of Exile 2 Intelligence Engine
> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **64 MCP tools** (`poe2brain-mc

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 468
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 252, 282, 289, 304, 314, 321, 333, 341, 356, 368, 374, 382, 391, 401, 411, 417, 424, 430]
```

2026-11-28 48 → 2026-12-27 430（+382）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a71d57cdf7ac` · [字段定义](../../DATASET.md)*
