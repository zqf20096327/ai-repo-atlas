# newstarbar/ModCrafting

⭐ 22 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/newstarbar/ModCrafting) · 个人维护 · 中文 README

**为 AI 编码 Agent 提供 Minecraft Fabric 等模组开发的 MCP 工具与工作台**

一个安装到用户已有 AI 编码 Agent 宿主的 MCP 工具服务器与本地浏览器工作台：提供 46 个 MCP 工具，覆盖新建/检查 Fabric、NeoForge、Forge 工程，查询 Minecraft 数据与 Wiki，运行 Gradle 构建并解析报错，浏览器端支持调内容参数、画贴图与体素模型；仅 fabric@1.21.4 内置 Observer 自动游戏内断言测试，其余目标构建后需人工验收。需要 Node.js 22.15+ 与按目标选择的 JDK，通过 npx 一行命令或离线安装包写入宿主配置，卸载可还原。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 个 MCP 工具 + 本地浏览器工作台（loopback 监听、一次性 token、任务隔离）
- 30 格目标矩阵：10 个 Minecraft 里程碑 × Fabric / NeoForge / Forge
- 安装器支持 26 个具名 Agent 宿主 + generic，写配置前备份为 .bak
- 内置 Observer V2 仅覆盖 fabric@1.21.4，输出通过/失败/证据不足三态报告

## 适用场景

- 让 Claude Code、Cursor 等 Agent 帮我新建并构建 Fabric 模组工程
- 在浏览器工作台里画物品贴图、捏 3D 体素模型、配配方和 GUI
- 对 fabric@1.21.4 目标让 Agent 自动开测试存档跑断言验证

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: > **English** — ModCrafting gives AI coding agents (Claude Code, Codex, Cursor, Qoder and 20+ others) 46 MCP tools 
> L160: - **MCP 后端** — 一个自包含的 `dist/mcp-server.js`（只用 Node 内置模块），通过 stdio 通信，同时承载 46 个 MCP 工具和工作台。
> L92: - **写模组** — 帮你检查或新建 Fabric / NeoForge / Forge 工程（10 个 Minecraft 里程碑），查 Minecraft 数据、Wiki 与 Fabric 文档，跑 Gradle 构建并告诉

## 星数曲线

```mermaid
xychart-beta
    title "newstarbar/ModCrafting 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-23"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-30 22 → 2026-12-23 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `89f7bd62386f` · [字段定义](../../DATASET.md)*
