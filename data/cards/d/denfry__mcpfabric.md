# denfry/mcpfabric

⭐ 36 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/denfry/mcpfabric) · [官网](https://modrinth.com/mod/mcpfabric) · 个人维护

**让 AI agent 通过 MCP 观察和操控 Minecraft 游戏的 mod 与服务器**

由 Fabric/NeoForge mod（内嵌本地 HTTP 桥）与 TypeScript MCP 服务器两部分组成：读取走 Minecraft 原生 API 输出结构化数据，写入（setblock/summon/tp 等）经命令分发器捕获输出，玩家控制接入原生按键管线，导航为自研 A*。支持 Minecraft 1.21.1–26.4.1，共 31 个分版本 jar。安全机制包括仅回环地址、bearer 认证、可开关的能力组与监督模式；支持单机多游戏实例与多客户端驱动。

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

- 自然语言游玩：移动、导航、挖矿、建造、战斗与背包操作
- 结构化观察：方块、实体、玩家、聊天、事件与截图
- 服务器管理：执行命令、编辑世界、管理实体与玩家
- 能力组开关与监督模式，默认仅回环 + bearer 认证

## 适用场景

- 让 AI agent 替玩家自然语言操作 Minecraft
- 把 AI 作为管理员运行和维护专用服务器
- 在开发环境中让 agent 测试 mod 的 UI 与行为

## 场景标签

 · 领域:游戏/Agent 接入

## 证据(README 行号)

> L29: MCP Fabric is a local-first Minecraft mod and Model Context Protocol server that gives AI agents
> L36: - **Bring your own AI:** works with Claude Desktop, Claude Code, and other MCP-compatible hosts.
> L60: `mcpfabric` has two parts: a Fabric / NeoForge mod that embeds a local HTTP bridge in Minecraft, and a small

## 星数曲线

```mermaid
xychart-beta
    title "denfry/mcpfabric 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 37
    line [25, 26, 27, 28, 29, 30, 31, 32, 35, 36, 36]
```

2026-12-04 25 → 2027-01-02 36（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7428269e605a` · [字段定义](../../DATASET.md)*
