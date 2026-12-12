# lifan-builds/poe2brain

⭐ 289 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/lifan-builds/poe2brain) · [官网](https://poe2brain.clifan.com/) · 个人维护 · 中文 README

**面向 AI 助手的 PoE2 游戏数据引擎：提供 61 个 MCP 工具与 JSON CLI**

以 Python 3.12+ 实现的 Path of Exile 2 数据引擎，暴露 61 个 MCP 工具与 1:1 JSON CLI 命令，供 Claude Code、Cursor、Codex、Cherry Studio 等 AI 客户端调用。核心机制包括：无头 LuaJIT PathOfBuilding-PoE2 守护进程做 DPS 审计、离线 SQLite + FTS5 数据库（769 条 GGG 关键词弹窗、57 条防幻觉规则）、官方 trade2 定价、精确制造概率求解与自校验的掉落过滤器编译器。不要求 POESESSID cookie，使用本地 PoB2 同步与 GGG OAuth 2.1 PKCE；Windows 无需 C 编译器。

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

- 61 个 MCP 工具与 JSON CLI 双接口，支持多客户端接入
- 无头 LuaJIT PoB2 守护进程，输出 Pinnacle DPS 审计与升级瓶颈
- 离线 SQLite + FTS5 数据库含 57 条 PoE2 防幻觉规则与中英双语数据
- 自校验 .filter 编译器、NeverSink 重样式与双语语音提示

## 适用场景

- 让 AI 助手回答 PoE2 机制、配装与制造概率问题
- 用 PoB2 权重搜索 trade2 上的真实 DPS 升级装备
- 批量检索 sleeper 等预设下的高 DPS 高机动 build
- 生成并校验不崩溃客户端的 PoE2 掉落过滤器

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11:  Give Claude Code, Cursor, Antigravity, Codex, or Cherry Studio
> L30: **`poe2brain`** replaces guesswork with a single typed Python 3.12+ engine exposing **61 MCP tools** (`poe2brain-mc

## 星数曲线

```mermaid
xychart-beta
    title "lifan-builds/poe2brain 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 24 --> 313
    line [48, 91, 121, 151, 173, 192, 213, 229, 237, 252, 282, 289]
```

2026-11-28 48 → 2026-12-12 289（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f499e06591dd` · [字段定义](../../DATASET.md)*
