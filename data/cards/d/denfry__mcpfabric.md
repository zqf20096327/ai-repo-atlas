# denfry/mcpfabric

⭐ 36 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/denfry/mcpfabric) · [官网](https://modrinth.com/mod/mcpfabric) · 个人维护

**让 AI agent 经 MCP 观察与操作 Minecraft 的模组+服务器**

由两部分组成：嵌入 Minecraft 的 Fabric/NeoForge 模组在本机暴露仅回环的 HTTP 桥（bearer 认证、能力开关），以及一个 TypeScript MCP 服务器把桥封装为 70+ 可发现工具。AI 客户端由此实现自然语言移动、挖掘、建造、战斗、读取方块/实体/截图、执行命令与管理服务器，支持单机多实例与多客户端统一驱动。支持 Minecraft 1.21.1–1.21.11 与 26.x，模组从 Modrinth 下载 jar 安装，MCP 服务器经 npm 分发。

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

- 70+ 工具覆盖玩家控制、世界读写、服务器管理与 UI 操作
- loopback HTTP 桥 + bearer token + enable* 能力开关与监督模式
- 单源码树经 Stonecutter 产出 16 个 Fabric 与 15 个 NeoForge 版本 jar
- MCPFABRIC_TOOLSETS 工具集按 play/admin/build 等场景裁剪

## 适用场景

- 让 Claude Desktop/Claude Code 等 MCP 客户端代玩 Minecraft
- 把 AI 接入专用服务器做管理与世界编辑
- 开发者在无人值守下测试模组 UI 与世界行为

## 场景标签

 · 领域:游戏/AI Agent 工具

## 证据(README 行号)

> L28: MCP Fabric is a local-first Minecraft mod and Model Context Protocol server that gives AI agents
> L57: `mcpfabric` has two parts: a Fabric / NeoForge mod that embeds a local HTTP bridge in Minecraft, and a small
> L35: - **Bring your own AI:** works with Claude Desktop, Claude Code, and other MCP-compatible hosts.

## 星数曲线

```mermaid
xychart-beta
    title "denfry/mcpfabric 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 24 --> 37
    line [25, 26, 27, 28, 29, 30, 31, 32, 35, 36]
```

2026-12-03 25 → 2027-01-01 36（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2c44f8b483eb` · [字段定义](../../DATASET.md)*
