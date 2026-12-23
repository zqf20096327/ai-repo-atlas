# lifan-builds/poe2brain

⭐ 401 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**面向 AI 助手与玩家的 PoE2 数据与计算引擎**

以 Python 3.12+ 引擎实现的 Path of Exile 2 数据与计算工具，通过 64 个 MCP 工具与 148 条 JSON-first CLI 命令，向 Claude Code、Cursor 等 AI 客户端提供 PoE2 机制知识库、无头 LuaJIT PoB2 构建审计、官方 trade2 价格、制作概率求解与 loot filter 编译校验。数据来自本地 SQLite+FTS5 离线库，不需要 POESESSID，Windows 上免 C 编译。附 22 题 75 检的 PoE2Bench 基准与可复现评分脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 64 个 MCP 工具与 148 条 CLI 命令（JSON 输出）
- 无头 LuaJIT PoB2 守护进程，支持构建审计与 what-if 沙箱
- SQLite+FTS5 离线知识库（921 条 GGG 弹窗、158 张机制卡、EN/zh-CN 等多语言）
- 7-trap loot filter 编译器与 Filter Doctor 校验，支持 EN/ZH 语音提示

## 适用场景

- 让 AI 助手基于 PoE2 1.0 数据回答机制与数值问题
- 在 PoB2 中审计构建 DPS 并诊断升级瓶颈
- 比较购买与自制装备的期望成本
- 生成并校验不崩溃的 PoE2 loot filter

## 场景标签

 · 领域:游戏/数据工具

## 证据(README 行号)

> L1: poe2brain — Agent-Native Path of Exile 2 Intelligence Engine
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **64 MCP tools** (`poe2brain-mc
> L99:     A["AI Agents & Players<br/>Claude Code · Cursor · Antigravity · Codex · Devin · Terminal"]

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13 --> 436
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 252, 282, 289, 304, 314, 321, 333, 341, 356, 368, 374, 382, 391, 401]
```

2026-11-28 48 → 2026-12-23 401（+353）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `07cc78438596` · [字段定义](../../DATASET.md)*
