# lifan-builds/poe2brain

⭐ 304 · Python · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**给 PoE2 玩家与 AI 助手提供游戏数据与构建计算引擎**

面向 Path of Exile 2 的 Python 引擎，暴露 61 个 MCP 工具与 96 条 CLI 命令，供玩家直接调用或接入 Claude Code/Cursor 等 AI 客户端。核心机制包括：无头 LuaJIT 运行 PathOfBuilding-PoE2 做 DPS 审计、离线 SQLite+FTS5 数据库做机制与词缀查证、官方 trade2 接口做定价与升级排序、制作概率求解器与拾取过滤器编译器。限制：需 Python 3.12+，数据同步依赖 GitHub Actions 滚动发布。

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

- 61 个 MCP 工具与 96 条 CLI 命令（--json 输出）
- 无头 LuaJIT PoB2 守护进程做可持续 DPS 审计与瓶颈诊断
- 离线 SQLite+FTS5 数据库：918 条 GGG 弹窗、16,443 条词缀层级、中英繁本地化
- 精确制作概率求解（MDP + Monte Carlo，p50/p80/p95）

## 适用场景

- 让 Claude Code/Cursor 通过 MCP 查询 PoE2 机制避免幻觉
- 用 sleeper 预设在 1 秒内筛出被低估的高 DPS 构建
- 计算制作词条命中概率并评估交易升级的真实 DPS 增益
- 生成并校验不会崩溃的 PoE2 拾取过滤器

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **61 MCP tools** (`poe2brain-mc

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 23 --> 329
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 252, 282, 289, 304]
```

2026-11-28 48 → 2026-12-13 304（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 low · 依据 README sha `375245d2e326` · [字段定义](../../DATASET.md)*
