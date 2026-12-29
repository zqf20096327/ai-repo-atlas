# lifan-builds/poe2brain

⭐ 438 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 PoE2 玩家与其 AI 助手提供准确游戏数据与计算的 MCP/CLI 引擎**

面向 Path of Exile 2 玩家及其接入的 AI 客户端（Claude Code、Cursor 等）的情报引擎：以 Python 3.12+ 实现，暴露 64 个 MCP 工具与 148 条 CLI 命令。核心机制包括无头 LuaJIT 运行 PathOfBuilding-PoE2 做 DPS 审计、本地 SQLite+FTS5 离线数据库（921 条官方关键词弹窗、158 张机制卡、5,073 个天赋点等）、官方 trade2 定价与制作概率精确求解、带自校验的掉落过滤器编译器。零 POESESSID，采用本地 PoB2 同步与 GGG OAuth 2.1 PKCE；Windows 无需 C 编译器。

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

- 64 个 MCP 工具 + 148 条 JSON-first CLI 命令，供 AI 客户端调用
- 无头 LuaJIT PoB2 守护进程做可持续 Pinnacle DPS 审计与瓶颈诊断
- 本地 SQLite+FTS5 离线数据库覆盖 PoE2 1.0 机制、宝石、基底与天赋
- 自带的 22 题 75 项检查离线基准 PoE2Bench 可 1 秒确定性复算

## 适用场景

- 把仓库地址发给 AI 助手自动完成克隆、依赖安装与 MCP 接入
- 用 AI 客户端查询 PoE2 机制、天赋与基底，避免 PoE1 混淆
- 对比购买与自制的期望成本，做装备升级与套件联合验证
- 生成并校验掉落过滤器规则与中英文语音提示

## 场景标签

 · 领域:游戏/数据与工具引擎

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **64 MCP tools** (`poe2brain-mc

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 90 --> 469
    line [121, 151, 173, 192, 213, 229, 237, 252, 282, 289, 304, 314, 321, 333, 341, 356, 368, 374, 382, 391, 401, 411, 417, 424, 430, 438, 438]
```

2026-11-30 121 → 2026-12-29 438（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `aae1463baa26` · [字段定义](../../DATASET.md)*
