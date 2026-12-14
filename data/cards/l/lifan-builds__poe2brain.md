# lifan-builds/poe2brain

⭐ 314 · Python · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 AI 助手提供 PoE2 游戏数据与计算的 MCP 引擎**

面向 Path of Exile 2 玩家的 Python 3.12+ 引擎，通过 61 个 MCP 工具与 132 个 CLI 命令暴露数据与计算能力：headless LuaJIT PoB2 守护进程做 DPS 审计，SQLite+FTS5 离线游戏数据库做机制与词条检索，接入官方 trade2 定价与构筑索引，含精确制造概率求解与 loot filter 编译校验。设计为零 POESESSID、Windows 免 C 编译，README 提供中英文与 Windows 安装文档。限制：目标游戏版本为 PoE2 1.0，引擎固定绑定特定 PoB2 版本。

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

- 61 个 MCP 工具 + 132 个 JSON 输出的 CLI 命令
- headless LuaJIT PathOfBuilding-PoE2 守护进程做 DPS 审计与构筑交换模拟
- 离线 SQLite + FTS5 数据库（918 条官方弹窗、1,352 颗宝石、16,443 条词条等）
- 接入官方 trade2 API 的三级定价路由与套利扫描

## 适用场景

- 让 Claude Code/Cursor 等 AI 助手回答 PoE2 机制与数据问题
- 按真实 DPS×移速×稀有度检索被低估的构筑
- 估算制造概率与交易升级的真实 DPS/EHP 增益
- 编译并校验 PoE2 loot filter 规则

## 场景标签

 · 领域:游戏/数据分析

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **61 MCP tools** (`poe2brain-mc
> L99:     A["AI Agents & Players<br/>Claude Code · Cursor · Antigravity · Codex · Devin · Terminal"]

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 22 --> 340
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 252, 282, 289, 304, 314]
```

2026-11-28 48 → 2026-12-14 314（+266）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `7e0b0c1c4fba` · [字段定义](../../DATASET.md)*
