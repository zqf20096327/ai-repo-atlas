# lifan-builds/poe2brain

⭐ 465 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**为 PoE2 agent 提供 15 个 MCP 工具的市场与构筑伴生包**

与 Path-of-Agents/pob4agents 配对使用的 MCP 工具包：自身不含 PoB2 Lua 引擎，提供 15 个与 pob4agents 无命名冲突的伴随工具，覆盖构筑里程碑 diff 掉落过滤器生成与校验、poe.ninja 快照与构筑检索、实时物价与制作 EV 排名（含 hours_to_fund）、货币套利扫描、Atlas 带货策略、同步的 PoE2 1.0 SQLite 游戏数据检索与机制 combo 发现。通过 uvx 或源码安装，并以 mcp.json 配置双栈服务器；明确声明零 POESESSID、零内存读取、零输入自动化，遵循 GGG ToS。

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

- 15 个 MCP 工具与 pob4agents（10 工具）零命名冲突的双栈架构
- 基于 build_profile/milestone_profile diff 的下一里程碑掉落过滤器生成与语法校验
- 实时物价 DPS-per-Divine/EHP-per-Divine、制作 EV（mean/P63/P80/P90）与 hours_to_fund
- 同步 PoE2 1.0 SQLite+FTS5 游戏数据（6 语言）与可执行的 pob2 验证片段

## 适用场景

- 让 AI agent 端到端完成从 meta 检索、模拟到实盘升级购买的流程
- 按构筑与里程碑自动生成并校验 PoE2 掉落过滤器
- 查询实时物价、制作期望成本与搬砖策略并扫描套利机会

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: poe2brain — 15-tool Path of Exile 2 companion MCP pack for pob4agents
> L13: `Path-of-Agents/pob4agents` (`pob2`) runs headless PoB2 LuaJIT calculation, what-if diffs, craft odds, and Trade2 q
> L40:     "poe2brain": { "command": "uvx", "args": ["poe2brain-mcp"] }

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 144 --> 494
    line [173, 192, 213, 229, 237, 252, 282, 289, 304, 314, 321, 333, 341, 356, 368, 374, 382, 391, 401, 411, 417, 424, 430, 438, 453, 462, 465]
```

2026-12-03 173 → 2027-01-01 465（+292）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `015997e1e774` · [字段定义](../../DATASET.md)*
