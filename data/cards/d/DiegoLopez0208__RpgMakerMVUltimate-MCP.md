# DiegoLopez0208/RpgMakerMVUltimate-MCP

⭐ 36 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/DiegoLopez0208/RpgMakerMVUltimate-MCP) · [官网](https://www.npmjs.com/package/rpgmaker-mv-mcp) · 个人维护

**让 AI agent 检查、编辑与试玩 RPG Maker MV 项目的 MCP 服务器**

一个 Model Context Protocol 服务器，通过 18 个工具让 AI agent 直接操作磁盘上的真实 RPG Maker MV 项目：读取整个项目并解释事件不触发、地图不可达等问题的原因；生成与手工风格一致的地图（RTP 模板克隆与语义化任务图两种路径，同 seed 结果可复现）；通过 WebSocket 桥接运行游戏并回报异常、玩家位置、截图与录制。需 Node.js 20.19+，经 npm、MCPB 包或源码运行，兼容 Claude Desktop/Claude Code/opencode 等 MCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个 MCP 工具：项目分析、事件/数据库编辑、地图生成与试玩
- 语义化地图生成按任务图构建，同 seed 结果一致且钥匙在门前可达
- live bridge 提供遥测、热重载、截图与 WebM 录制
- 106 个内置 RTP 地图模板与 21 种主题

## 适用场景

- 排查 MV 项目中事件不触发、传送失效、变量未置位等隐藏问题
- 让 AI agent 按主题批量生成可通关的地图并自动接线事件
- 在 AI 编辑地图后热重载并录制试玩证据做验证

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L18: A Model Context Protocol server that lets an AI agent inspect and edit a **real RPG Maker MV project on disk** thro
> L85: Works with Claude Desktop, Claude Code, opencode, and any MCP-compatible client.

## 星数曲线

```mermaid
xychart-beta
    title "DiegoLopez0208/RpgMakerMVUltimate-MCP 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-12-04 33 → 2027-01-02 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `15dfb87c1036` · [字段定义](../../DATASET.md)*
