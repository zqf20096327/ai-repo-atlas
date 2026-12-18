# lifan-builds/poe2brain

⭐ 356 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 AI 助手提供 PoE2 可验证数据的 MCP/CLI 引擎**

面向 AI 客户端与玩家的 Path of Exile 2 数据引擎，通过 63 个 MCP 工具（poe2brain-mcp）与 139 条 CLI 命令输出 JSON 结果。核心机制包括：headless LuaJIT 运行 PathOfBuilding-PoE2 计算真实 DPS、同步的离线 SQLite+FTS5 数据库（918 条 GGG 关键词、1,352 颗宝石等）、官方 trade2 价格接入、制造概率精确求解与七类陷阱 loot filter 编译器。不请求 POESESSID，Windows 无需 C 编译器；README 附自建 22 题 75 检查项的 PoE2Bench 离线基准与结果复现脚本。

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

- 63 个 MCP 工具 + 139 条 JSON-first CLI 命令
- headless LuaJIT PoB2 守护进程做可持续 DPS 审计
- 离线 SQLite+FTS5 数据库覆盖 PoE2 1.0 数据并支持中文名
- 零 POESESSID，采用 GGG OAuth 2.1 PKCE

## 适用场景

- 让 Claude Code/Cursor 等助手回答 PoE2 机制问题而不混入 PoE1 说法
- 对比 unfinished 装备的真实 DPS 升级并列出购买链接
- 估算制造配方的 p50/p80/p95 成本分布
- 生成与校验 PoE2 loot filter 规则

## 场景标签

 · 领域:游戏数据/AI Agent 工具

## 证据(README 行号)

> L1: poe2brain — Agent-Native Path of Exile 2 Intelligence Engine
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **63 MCP tools** (`poe2brain-mc
> L99:     A["AI Agents & Players<br/>Claude Code · Cursor · Antigravity · Codex · Devin · Terminal"]

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 18 --> 386
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 252, 282, 289, 304, 314, 321, 333, 341, 356]
```

2026-11-28 48 → 2026-12-18 356（+308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `621a8f131519` · [字段定义](../../DATASET.md)*
