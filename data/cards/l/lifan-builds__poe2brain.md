# lifan-builds/poe2brain

⭐ 462 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**为 AI 助手接入 PoE2 机制计算与数据的 MCP/CLI 引擎**

面向 Path of Exile 2 玩家与其 AI 助手的情报引擎：通过无头 LuaJIT 运行 PathOfBuilding-PoE2 计算构筑 DPS/EHP，内置离线 SQLite+FTS5 游戏数据（机制卡、宝石、基底、天赋树）与官方 trade2 价格、制造概率求解器、战利品过滤器编译器。以 148 条 JSON CLI 命令与 64 个 MCP 工具暴露，供 Claude Code/Cursor 等客户端调用；无需 POESESSID，Windows 零编译，Python 3.12+，GPL-3.0。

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

- 64 个 MCP 工具与 148 条 CLI 命令（--json 输出）
- 无头 LuaJIT PathOfBuilding-PoE2 构筑审计与 what-if 沙盒
- 离线 SQLite+FTS5 数据库：921 条官方关键词弹窗、158 张机制卡、中/俄/韩/日实体名
- 战利品过滤器编译器与 Filter Doctor 校验，英文/中文语音提示

## 适用场景

- 让 AI 助手准确回答 PoE2 机制与构筑数值而非混入 PoE1 规则
- 扫描 poe.ninja 梯队寻找被低估的构筑
- 对比购买与自制的期望成本并组队升级装备
- 生成适配实时物价的战利品过滤器

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L34: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **64 MCP tools** (`poe2brain-mc

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 120 --> 493
    line [151, 173, 192, 213, 229, 237, 252, 282, 289, 304, 314, 321, 333, 341, 356, 368, 374, 382, 391, 401, 411, 417, 424, 430, 438, 453, 462]
```

2026-12-02 151 → 2026-12-31 462（+311）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `a0ce3b138e06` · [字段定义](../../DATASET.md)*
