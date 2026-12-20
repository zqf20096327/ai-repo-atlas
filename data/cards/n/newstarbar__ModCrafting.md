# newstarbar/ModCrafting

⭐ 22 · TypeScript · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/newstarbar/ModCrafting) · 个人维护 · 中文 README

**给 AI 编码 Agent 提供 Minecraft 模组开发的 MCP 工具与本地工作台**

面向 Claude Code、Codex、Cursor 等 AI 编码宿主的 MCP 工具集与本地浏览器工作台：支持新建/检查 Fabric、NeoForge、Forge 工程（10 个 Minecraft 里程碑 × 3 个加载器），查询游戏数据与文档，运行 Gradle 构建并报告错误；工作台提供内容参数、配方、GUI、贴图与 3D 体素模型的本地编辑。构建验证分 declared/build-only/supported 三级证据，目前仅 fabric@1.21.4 内置游戏内测试 Observer，尚无 supported 目标。不包含游戏本体、启动器或账号系统。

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

- 46 个 MCP 工具，通过自包含 Node 后端 stdio 通信
- 安装器支持 26 个具名 Agent 宿主 + generic MCP 客户端
- 本地浏览器工作台：内容、配方、GUI、贴图、体素模型编辑，按任务隔离草稿
- 仅 fabric@1.21.4 内置 Observer 游戏内断言测试，输出三态报告

## 适用场景

- 让 Claude Code 等 Agent 新建并构建 Fabric 模组工程
- 在本地浏览器工作台里配置物品、配方、GUI 与模型
- 对 fabric@1.21.4 目标自动跑游戏内断言验证

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: > **English** — ModCrafting gives AI coding agents (Claude Code, Codex, Cursor, Qoder and 20+ others) 46 MCP tools 
> L154: - **MCP 后端** — 一个自包含的 `dist/mcp-server.js`（只用 Node 内置模块），通过 stdio 通信，同时承载 46 个 MCP 工具和工作台。

## 星数曲线

```mermaid
xychart-beta
    title "newstarbar/ModCrafting 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-20"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-30 22 → 2026-12-20 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `328500dabafa` · [字段定义](../../DATASET.md)*
