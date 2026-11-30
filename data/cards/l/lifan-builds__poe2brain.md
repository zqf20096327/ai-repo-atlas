# lifan-builds/poe2brain

⭐ 121 · Python · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**为 PoE2 玩家与 AI Agent 提供 0.5.5 版本机制计算与查询的引擎**

面向 Path of Exile 2 (Patch 0.5.5) 的 Python 3.12+ 引擎，提供 48 个 MCP 工具与 JSON 输出的 CLI 命令，数据源包括离线 SQLite+FTS5 数据库、无头 LuaJIT PathOfBuilding-PoE2 守护进程、官方 trade2 定价、精确制造概率求解器与 loot filter 编译器。定位为 AI 客户端（Claude Code/Cursor 等）接入的知识与计算后端，自述无需 POESESSID、Windows 零编译。附 22 题离线基准 PoE2Bench-0.5.5 及复现脚本。安装通过 git clone + uv sync 完成。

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

- 48 个 MCP 工具 + 1:1 JSON CLI 命令，供 AI Agent 调用
- 无头 LuaJIT PoB2 计算：dewatering 审计、升级瓶颈诊断、what-if 沙盒
- 离线 SQLite+FTS5 数据库含 769 条 GGG 弹窗与 54 条 0.5.5 反幻觉规则，支持 zh-CN/zh-TW 别名
- 7-trap 校验的 loot filter 编译器与双语语音提示生成

## 适用场景

- 让 Claude Code/Cursor 等 Agent 直接查询 PoE2 机制与计算 DPS
- 按 sleeper 等 preset 在构建索引中筛选低关注高 DPS 构建
- 计算制造概率并扫描制造成本利润
- 生成并校验符合 0.5.5 的 loot filter

## 场景标签

 · 领域:游戏/数据工具

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **48 MCP tools** (`poe2brain-mc

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 41 --> 128
    line [48, 91, 121]
```

2026-11-28 48 → 2026-11-30 121（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `caa5b226cb5e` · [字段定义](../../DATASET.md)*
