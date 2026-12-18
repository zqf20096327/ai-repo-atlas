# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 103 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的社区 MiniApp 插件集合**

MiniMax Code 桌面应用的官方社区插件仓库，收录以 MiniMax Plugin 形式打包的交互式应用，按 plugins/<github-username>/<plugin-id>/ 组织，开发者可通过 pull request 贡献。插件运行于 Electron 主机中，由页面渲染层、Node.js 应用层与能力/数据访问层协作，Agent 通过主机 MCP 客户端通信，凭据由主机管理。收录直播控制台、Token 用量面板、视频编辑、CAD 模型查看器、Bot 团队等 20 余个应用，多数依赖 MiniMax Code 环境，其中两个为官方插件，部分要求 MiniMax Code 3.1.2 及以上。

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

- 以 MiniMax Plugin 形式打包的交互式应用集合，社区可 PR 贡献
- Electron 主机 + Node.js 应用层 + MCP 客户端的四层架构
- 包含直播控制、视频编辑、CadQuery 模型查看器、Bot 团队等 20 余个应用
- 两个官方插件（Self-drive Route Planner、MiniMax Bot）

## 适用场景

- 在 MiniMax Code 中下载安装社区插件扩展工作流
- 参考现有插件源码开发自己的 MiniApp
- 用 Bot 团队插件把 MiniMax Code 组成多 Bot 协作
- 通过 Token 用量面板查看本地用量

## 场景标签

 · 领域:Agent 插件生态/桌面工具

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:
> L47: - **Application layer (Node.js):** The Node process owns data aggregation, transformation and processing, business 

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 75 --> 103
    line [77, 78, 79, 81, 83, 84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 101]
```

2026-11-19 77 → 2026-12-18 101（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c7c7911472b3` · [字段定义](../../DATASET.md)*
