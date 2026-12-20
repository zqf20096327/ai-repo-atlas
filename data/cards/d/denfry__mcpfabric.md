# denfry/mcpfabric

⭐ 30 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/denfry/mcpfabric) · [官网](https://modrinth.com/mod/mcpfabric) · 个人维护

**让 AI agent 通过 MCP 观察与操作 Minecraft 的 mod+MCP 服务器**

由两部分组成：一个 Fabric/NeoForge mod 在 Minecraft 内嵌本地 HTTP 桥接（仅回环地址、bearer 认证、能力开关），以及一个 TypeScript MCP 服务器把桥接暴露为 70+ 可发现工具。AI agent 借此以自然语言移动、挖矿、建造、战斗、管理背包，读取方块/实体/聊天/截图等结构化观察，或以管理员身份执行命令与编辑世界。支持 Minecraft 1.21.1–1.21.11 与 26.1–26.3，mod 需放入 mods/ 目录，MCP 服务器经 npm 分发，多实例与 supervised 等受限模式可配置。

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

- 70+ 工具覆盖游玩、观察与服务器管理，支持按工具集（play/admin/build）裁剪上下文
- 本地优先：仅回环 HTTP 桥接、bearer 认证、按能力组开关危险操作
- 单源码树经 Stonecutter 产出 14 个 Fabric 与 13 个 NeoForge 版本 jar
- 多游戏实例支持：每实例独立发现文件，可经 list_clients 一服务器驱动多客户端

## 适用场景

- 让 Claude 等 MCP 客户端代替玩家在 Minecraft 中游玩探索
- 以 AI 管理员身份运维专用服务器（命令、实体、玩家管理）
- 自动化测试 mod 界面与游戏功能

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: MCP Fabric is a local-first Minecraft mod and Model Context Protocol server that gives AI agents
> L57: `mcpfabric` has two parts: a Fabric / NeoForge mod that embeds a local HTTP bridge in Minecraft, and a small
> L58: TypeScript MCP server that exposes the bridge as discoverable tools.

## 星数曲线

```mermaid
xychart-beta
    title "denfry/mcpfabric 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 19 --> 31
    line [20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-21 20 → 2026-12-20 30（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fa2c3bfb8758` · [字段定义](../../DATASET.md)*
