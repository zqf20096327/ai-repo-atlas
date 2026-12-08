# lifan-builds/poe2brain

⭐ 237 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 PoE2 玩家与其 AI 助手提供游戏数据的查询引擎与 MCP 工具集**

面向 Path of Exile 2 的 Python 3.12+ 引擎，以 JSON-first CLI（poe2 命令）与 MCP 服务器两种形式暴露工具，供 AI 客户端（Claude Code、Cursor 等）与玩家调用。机制上依赖无头 LuaJIT 运行 PathOfBuilding-PoE2 计算 DPS、离线 SQLite+FTS5 数据库存储游戏机制与物品数据、接入官方 trade2 与第三方价格源、含制造概率求解与 .filter 掉落过滤编译校验。使用本地 PoB2 同步与 GGG OAuth，README 声明不使用 POESESSID。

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

- 61 个 MCP 工具与 1:1 JSON CLI 命令双入口
- 无头 LuaJIT PathOfBuilding-PoE2 守护进程计算 DPS/EHP 与升级瓶颈
- 离线 SQLite + FTS5 数据库含 769 条 GGG 关键词弹窗与 57 条防幻觉规则
- 自校验 .filter 编译器、NeverSink 重样式与双语语音提示

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端查询 PoE2 机制并避免 PoE1 规则混淆
- 按真实 DPS×移速×稀有度排序查找 sleeper 构建
- 模拟制造概率与成本并扫描制造利润
- 生成并校验不掉线的 PoE2 掉落过滤器

## 场景标签

 · 领域:游戏/游戏数据工具

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **61 MCP tools** (`poe2brain-mc
> L99:     A["AI Agents & Players<br/>Claude Code · Cursor · Antigravity · Codex · Devin · Terminal"]

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 30 --> 255
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 237]
```

2026-11-28 48 → 2026-12-08 237（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ffc4593cc48c` · [字段定义](../../DATASET.md)*
