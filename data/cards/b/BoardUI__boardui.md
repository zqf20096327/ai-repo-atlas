# BoardUI/boardui

⭐ 1,718 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/BoardUI/boardui) · [官网](https://www.boardui.com) · 组织维护

**面向 AI agent 界面的 React 设计系统，含可部署聊天应用**

BoardUI 将 agent 产品所需组件（composer、agent 进度、思考指示、agent 日志）与常规仪表盘组件统一为 90 个免费源文件组件，通过 npx CLI 以源码形式复制进用户项目而非作为依赖安装。仓库首页本身是一个可部署的聊天应用，读取用户自己的模型 key 并在服务端流式回复。组件基于 React Aria Components 与 Tailwind CSS v4，提供 Figma 语义 token、RTL 支持，并附带 MCP server 与 agent skill 供编码 agent 浏览和安装组件。Pro 项不在本仓库，仓库不接受 pull request。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90 个免费组件以源文件形式安装（npx boardui add），可任意修改
- 首页为可部署 AI 聊天应用，key 服务端读取、不进浏览器
- 提供 MCP server 与 agent skill，供 Claude Code/Cursor 等 agent 安装组件
- 400+ 语义 token、Figma 优先、支持 RTL 与深浅色主题

## 适用场景

- 为 AI 聊天或 agent 产品搭建前端界面
- 用编码 agent 按统一设计规范快速安装组件
- 用自己的模型 key 部署一个演示聊天站点

## 场景标签

 · 领域:前端/设计系统

## 证据(README 行号)

> L11: BoardUI is a React design system for agentic interfaces: the parts an AI product needs and the parts every dashboar
> L203: - **Agent-native.** MCP server, agent skill, `AGENTS.md` rules and `llms.txt`, so coding agents build with the sys
> L207: - All 90 free items as source: base components, application blocks, tokens and type scale. The catalogue is below.

## 星数曲线

```mermaid
xychart-beta
    title "BoardUI/boardui 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1239 --> 1761
    line [1282, 1289, 1300, 1315, 1325, 1379, 1444, 1460, 1465, 1479, 1499, 1529, 1538, 1543, 1551, 1558, 1566, 1575, 1604, 1621, 1626, 1647, 1674, 1684, 1700, 1713, 1718]
```

2026-11-27 1,282 → 2026-12-26 1,718（+436）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4110d8aec4c2` · [字段定义](../../DATASET.md)*
