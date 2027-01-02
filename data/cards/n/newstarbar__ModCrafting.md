# newstarbar/ModCrafting

⭐ 23 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/newstarbar/ModCrafting) · 个人维护 · 中文 README

**给 AI 编码 Agent 提供 Minecraft Fabric 等模组开发的 MCP 工具集**

面向 AI 编码 Agent 的 Minecraft 模组开发工具集：通过 npm 安装后向 27 个具名 Agent 宿主（Claude Code、Codex、Cursor、Gemini CLI 等）写入 46 个 MCP 工具配置，并启动仅监听本机的浏览器工作台，用于新建/检查工程、生成内容与贴图、跑 Gradle 构建和游戏内断言测试。覆盖 10 个 Minecraft 里程碑 × Fabric/NeoForge/Forge；构建验证目前仅 8 个 Fabric 里程碑达 build-only，游戏内测试仅 fabric@1.21.4 内置 Observer，尚无 supported 目标。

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

- 46 个 MCP 工具 + 本地浏览器工作台，支持 27 个具名 Agent 宿主与 generic 客户端
- 30 格目标矩阵：10 个 Minecraft 里程碑 × Fabric/NeoForge/Forge，证据分级 declared→build-only→supported
- fabric@1.21.4 内置 Observer V2 自动游戏测试，输出通过/失败/证据不足三态结论
- 安装器只改宿主配置中一项并先备份 .bak，可 uninstall 干净还原

## 适用场景

- 用 Claude Code 等 Agent 新建并迭代 Fabric/NeoForge/Forge 模组工程
- 在本地浏览器里调配方、画贴图、捏 3D 体素模型和 GUI
- 构建后对 fabric@1.21.4 目标跑自动化游戏内断言测试
- 公司代理/网络不通时用离线安装包完成部署

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: > **English** — ModCrafting gives AI coding agents (Claude Code, Codex, Cursor, Qoder and 20+ others) 46 MCP tools 
> L92: - **写模组** — 帮你检查或新建 Fabric / NeoForge / Forge 工程（10 个 Minecraft 里程碑），查 Minecraft 数据、Wiki 与 Fabric 文档，跑 Gradle 构建并告诉
> L161: - **MCP 后端** — 一个自包含的 `dist/mcp-server.js`（只用 Node 内置模块），通过 stdio 通信，同时承载 46 个 MCP 工具和工作台。

## 星数曲线

```mermaid
xychart-beta
    title "newstarbar/ModCrafting 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-27", "2027-01-02"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-03 22 → 2027-01-02 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `429d9cdd7c04` · [字段定义](../../DATASET.md)*
