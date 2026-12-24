# lifan-builds/poe2brain

⭐ 411 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**为 AI Agent 提供 PoE2 准确游戏数据的引擎与工作台**

面向 Path of Exile 2 (1.0) 的 Python 3.12+ 引擎，向 Claude Code、Cursor、Codex 等 AI 客户端暴露 64 个 MCP 工具与 148 个 CLI 命令。核心机制包括：无头 LuaJIT 驱动的 PathOfBuilding-PoE2 守护进程做构建审计与 DPS 计算、离线 SQLite+FTS5 游戏数据库（921 条 GGG 关键词弹窗、1,352 颗宝石等）做机制问答接地、官方 trade2 定价与打造概率求解、自验证掉落过滤器编译器。声明不要求 POESESSID，Windows 无需 C 编译器，附 22 题 75 检查项的 PoE2Bench 离线基准与复现脚本。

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

- 64 个 MCP 工具 + 148 个 CLI 命令，JSON-first 输出供 Agent 调用
- 无头 LuaJIT PathOfBuilding-PoE2 守护进程，可持续 Pinnacle DPS 审计与瓶颈诊断
- 离线 SQLite + FTS5 数据库（机制卡、宝石、基底、词缀等）支持中英等多语言查询
- 7-trap 过滤器编译器与 Filter Doctor 验证，附 PoE2Bench 离线基准

## 适用场景

- 让 AI 助手回答 PoE2 机制问题时接地到官方游戏数据
- 在对话式客户端里做构建导入、审计与配装升级排序
- 对比直购与半成品打造的期望成本
- 生成并验证 PoE2 掉落过滤器规则

## 场景标签

 · 领域:游戏/Agent 工具链

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **64 MCP tools** (`poe2brain-mc

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12 --> 447
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 252, 282, 289, 304, 314, 321, 333, 341, 356, 368, 374, 382, 391, 401, 411]
```

2026-11-28 48 → 2026-12-24 411（+363）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `206e35622abd` · [字段定义](../../DATASET.md)*
