# lifan-builds/poe2brain

⭐ 229 · Python · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 AI 客户端与玩家提供 PoE2 0.5.5 版本数据与计算的工具**

面向 Path of Exile 2 (0.5.5) 的 Python 3.12+ 引擎与工作台：以 headless LuaJIT 运行 PathOfBuilding-PoE2 做配装计算与去膨胀审计，内置离线 SQLite+FTS5 数据库（769 条官方关键词弹窗、54 条防幻觉规则、23 个升华等），并提供 57 个 MCP 工具与 1:1 JSON CLI 命令，覆盖构筑检索、Trade2 升级对比、制作概率（MDP+Monte Carlo）与 loot filter 编译校验。通过 GGG OAuth 2.1 PKCE 而非 POESESSID 访问账号数据，Windows 零 C 编译器安装。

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

- 57 个 MCP 工具 + JSON CLI 双形态输出，面向 Claude Code/Cursor/Codex 等 AI 客户端
- Headless LuaJIT PoB2 计算与 dewatering 审计，输出升级瓶颈诊断
- 离线 SQLite+FTS5 数据库含 54 条防幻觉规则与中英双语别名
- 22 题 75 检查项的离线基准 PoE2Bench-0.5.5，可 1 秒确定性重评

## 适用场景

- 让我用的 AI 助手在 PoE2 里不再引用 PoE1 机制
- 快速检索被低估的高 DPS 高机动构筑
- 对比仓库里未完成的武器哪个真实 DPS 提升更多
- 计算制作概率与成本，编译校验 loot filter

## 场景标签

 · 领域:游戏/工具

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **57 MCP tools** (`poe2brain-mc

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 30 --> 247
    line [48, 91, 121, 151, 173, 192, 213, 229]
```

2026-11-28 48 → 2026-12-06 229（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5beb8bb6359a` · [字段定义](../../DATASET.md)*
