# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 103 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的社区 MiniApp 插件目录**

MiniMax Code 桌面应用的官方社区插件仓库：以 MiniMax Plugin 形式打包的交互式应用合集，按 plugins/<github-username>/<plugin-id>/ 目录组织，任何人可通过 pull request 贡献。插件在宿主中运行，宿主提供 Electron 页面托管、插件安装发布、Node 进程生命周期与权限凭据管理，页面经宿主 MCP 客户端与 Agent 通信。收录直播控制台、Token 用量面板、视频编辑、模型管理、Bot 团队等 30 余个插件，部分为官方插件且要求 MiniMax Code 3.1.2+。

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

- 插件按作者目录组织，PR 即可贡献 MiniApp
- 四层架构：Electron 宿主、Chromium 展示层、Node 应用层、能力与数据访问
- 宿主 MCP 客户端作为 Agent 与插件的通信中介，凭据保留在宿主
- 收录 30 余个插件，含官方插件与社区插件

## 适用场景

- 为 MiniMax Code 桌面应用查找和安装社区插件
- 下载插件源码作为自己开发 MiniApp 的起点
- 扩展直播、视频编辑、模型管理等垂直工作流

## 场景标签

 · 领域:AI 应用生态/插件目录

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:
> L50: The MiniMax Code Agent communicates through the host MCP client. Business requests and page data move between the p

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19"]
    y-axis "stars" 75 --> 105
    line [77, 78, 79, 81, 83, 84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 103]
```

2026-11-20 77 → 2026-12-19 103（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7fd4569d7a7d` · [字段定义](../../DATASET.md)*
