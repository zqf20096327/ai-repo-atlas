# lifan-builds/poe2brain

⭐ 333 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 AI 助手与玩家提供 PoE2 精确数据与计算的 MCP/CLI 引擎**

面向 Path of Exile 2 的 Python 3.12+ 引擎，以 61 个 MCP 工具与 132 条 JSON CLI 命令形式输出数据与计算：无头 LuaJIT 驱动的 PathOfBuilding-PoE2（DPS 审计、配装交换）、同步的离线 SQLite+FTS5 数据库、官方 trade2 定价、精确工艺概率求解与掉落过滤器编译校验。通过 MCP 接入 Claude Code、Cursor、Codex 等 AI 客户端；不要求 POESESSID，Windows 无需 C 编译器，附带 PoE2Bench 基准。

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

- 61 个 MCP 工具 + 132 条 CLI 命令，输出 JSON
- 无头 LuaJIT PoB2 提供 Pinnacle DPS 审计与升级瓶颈诊断
- 离线 SQLite+FTS5 数据库覆盖 918 条 GGG 关键词、5,073 个天赋节点等，支持中文名
- 零 POESESSID：本地 PoB2 同步 + 官方 GGG OAuth 2.1 PKCE

## 适用场景

- 让 AI 助手接入 PoE2 机制与配装计算，避免 PoE1 机制混淆
- 按真实 DPS×移速×稀有度检索冷门构建
- 计算工艺概率与升级收益，做交易与套利分析
- 编译并校验 PoE2 掉落过滤器规则

## 场景标签

 · 领域:游戏数据工具/AI Agent 基础设施

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **61 MCP tools** (`poe2brain-mc
> L99:     A["AI Agents & Players<br/>Claude Code · Cursor · Antigravity · Codex · Devin · Terminal"]

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 20 --> 361
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 252, 282, 289, 304, 314, 321, 333]
```

2026-11-28 48 → 2026-12-16 333（+285）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 low · 依据 README sha `eed4b6f88c10` · [字段定义](../../DATASET.md)*
