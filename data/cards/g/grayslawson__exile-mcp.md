# grayslawson/exile-mcp

⭐ 17 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/grayslawson/exile-mcp) · [官网](https://exilemcp.com) · 个人维护

**为 PoE2 玩家提供 MCP server 与 CLI：制作计算、比价、词缀正则与配装数学**

面向 Path of Exile 2 1.0.1 玩家的 MCP server 与终端 CLI，提供确定性制作计算器、Trade2 实时比价、0 误报 waystone 正则编译、loot filter 修复与可选的无头 PoB2 LuaJIT DPS/EHP 数学。可通过 npx 一条命令接入 Claude Code、Cursor 等 15+ AI 客户端，core 配置暴露 10 个工具，full 配置暴露 68 工具与 13 资源；全部工具也可无 AI 直接在终端离线使用，无需 API key。所有本地安装依赖 Node.js 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server + CLI 双形态，68 工具/13 资源（full profile）
- 离线制作数学、正则编译与 filter 修复零 API key 可用
- 一条 npx 命令接入 Claude Code/Cursor 等 15+ 客户端
- 可选手头 PoB2 LuaJIT 引擎输出精确 DPS/EHP 增量

## 适用场景

- 制作装备前查看合法下一步与废件警告
- 批量比对仓库物品的 Trade2 价格
- 生成或修复 PoE2 掉落过滤器文件
- 审计 PoB2 导出并寻找百件以内的升级路线

## 场景标签

 · 领域:游戏/工具

## 证据(README 行号)

> L7: An open-source Path of Exile 2 (`1.0.1`) **MCP server** and CLI combining a deterministic **crafting calculator**, l
> L82: Configure a single client with flags like `init --claude`, `init --cursor`, `init --codex`, or `init --t3 --global`

## 星数曲线

```mermaid
xychart-beta
    title "grayslawson/exile-mcp 星数(近 13 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 18
    line [3, 4, 5, 7, 8, 10, 12, 13, 14, 15, 16, 17, 17]
```

2026-12-14 3 → 2027-01-02 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b1ca3eb6a0c0` · [字段定义](../../DATASET.md)*
