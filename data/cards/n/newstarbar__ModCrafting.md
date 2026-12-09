# newstarbar/ModCrafting

⭐ 22 · TypeScript · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/newstarbar/ModCrafting) · 个人维护 · 中文 README

**给 AI 编码 Agent 提供 43 个 Minecraft Fabric 模组开发 MCP 工具**

ModCrafting 为 Claude Code、Codex、Cursor 等 26 个具名 AI 编码 Agent 宿主提供 43 个 MCP 工具和一个仅监听本机的浏览器工作台，覆盖 Minecraft 模组的工程创建、内容生成（物品/方块/配方/GUI/贴图/模型）、Gradle 构建与游戏内测试验证。支持 10 个 Minecraft 里程碑 × Fabric/NeoForge/Forge 共 30 个目标，目标按 declared/build-only/supported 三级证据标注，当前无 supported 目标；游戏内自动测试仅限 fabric@1.21.4。不包含游戏本体、启动器或账号系统，GPL-3.0 许可。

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

- 43 个 MCP 工具，自包含 Node 后端通过 stdio 通信
- 26 个具名宿主 + generic 的安装器，按官方文档路径写入并自动备份
- 本机浏览器工作台：内容参数、配方、GUI、贴图、3D 体素模型编辑，草稿按任务隔离
- Observer V2 对 fabric@1.21.4 自动开测试存档并输出三态验证报告

## 适用场景

- 用 Claude Code/Cursor 等 Agent 新建和修改 Fabric/NeoForge/Forge 模组工程
- 在浏览器工作台里画物品贴图、捏 3D 模型、配配方并生成到工程
- 跑真实 Gradle 构建定位模组编译报错
- 对 fabric@1.21.4 目标自动执行游戏内断言测试

## 场景标签

`编码 Agent` `代码生成` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: > **English** — ModCrafting gives AI coding agents (Claude Code, Codex, Cursor, Qoder and 20+ others) 43 MCP tools 
> L153: - **MCP 后端** — 一个自包含的 `dist/mcp-server.js`（只用 Node 内置模块），通过 stdio 通信，同时承载 43 个 MCP 工具和工作台。
> L95: 安装器支持 **26 个具名宿主 + generic**，每个宿主都按它官方文档确认过的方式写入，不会瞎猜路径。

## 星数曲线

```mermaid
xychart-beta
    title "newstarbar/ModCrafting 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-30 22 → 2026-12-09 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5ab54f084f60` · [字段定义](../../DATASET.md)*
