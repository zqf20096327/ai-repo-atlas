# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 112 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的官方社区 MiniApp 插件合集**

面向 MiniMax Code 桌面应用的官方社区插件仓库：MiniApps 以 MiniMax 插件形式打包，按 plugins/<github-username>/<plugin-id>/ 目录组织，社区成员可通过 PR 贡献。README 提供架构说明（Electron 宿主、Chromium 展示层、Node.js 应用层、连接器/MCP 能力层），并列出直播控制、Token 用量看板、视频编辑、CadQuery 查看器、Bot 团队等 20 余个插件及作者。产品理念强调 Human-in-the-Loop，用户需在 MiniMax Code 内手动安装插件。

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

- 收录 20 余个社区与官方 MiniApp 插件，附源码与使用说明
- 四层架构：Electron 宿主管理、Chromium 渲染、Node.js 应用层、连接器/MCP 能力层
- 通过宿主 MCP 客户端与 Agent 通信，凭证与控制保留在宿主
- 含官方插件 Self-drive Route Planner 与 MiniMax Bot

## 适用场景

- 为 MiniMax Code 下载安装直播控制、规划、编辑等场景插件
- 参考插件源码开发自己的 MiniApp 并提交 PR
- 用 Token 用量看板、Session Trajectory 等工具查看账号与模型使用情况

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:
> L50: The MiniMax Code Agent communicates through the host MCP client. Business requests and page data move between the p

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 82 --> 114
    line [84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 103, 104, 107, 108, 110, 111, 112, 112]
```

2026-11-30 84 → 2026-12-29 112（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `dfb61a5aba0f` · [字段定义](../../DATASET.md)*
