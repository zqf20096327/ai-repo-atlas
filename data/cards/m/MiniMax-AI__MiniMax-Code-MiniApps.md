# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 110 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面端的社区 MiniApp 插件合集仓库**

面向 MiniMax Code 桌面应用的官方社区插件仓库：插件以 MiniMax Plugin 形式打包，按 `plugins/<github-username>/<plugin-id>/` 组织，任何人都可通过 PR 贡献；用户下载后手动装入 MiniMax Code 使用。README 提出 Agent OS 与 Human-in-the-Loop 理念，插件通过 Electron 宿主的四层架构（宿主管理/Chromium 展示/Node 应用层/连接器与 MCP 数据访问）运行，Agent 经宿主 MCP 客户端与插件通信。收录直播控制台、Token 用量看板、视频编辑、CAD 查看器、Bot 团队等约 28 个插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 28 个自包含插件包，按作者目录组织并附源文件与使用说明
- 四层架构：宿主管理凭证与权限，业务逻辑留在插件内
- 插件经统一工具入口获得 Connector/MCP 访问外部服务的能力
- 含官方插件（Self-drive Route Planner、MiniMax Bot）

## 适用场景

- 为 MiniMax Code 桌面端查找并安装社区插件
- 下载插件源码作为自己开发 MiniApp 的起点
- 通过 PR 向社区贡献自己的插件应用

## 场景标签

 · 领域:AI 应用生态/插件平台

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L47: - **Application layer (Node.js):** The Node process owns data aggregation, transformation and processing, business 
> L50: The MiniMax Code Agent communicates through the host MCP client. Business requests and page data move between the p

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 81 --> 112
    line [83, 84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 103, 104, 107, 108, 110, 110]
```

2026-11-27 83 → 2026-12-26 110（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c55558cb2311` · [字段定义](../../DATASET.md)*
