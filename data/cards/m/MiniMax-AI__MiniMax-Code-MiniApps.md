# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 112 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的社区 MiniApp 插件合集仓库**

MiniMax Code 桌面应用的官方社区插件仓库：将打包为 MiniMax Plugin 的交互式应用（MiniApps）按作者目录组织，开发者可通过 PR 贡献插件，用户下载后在 MiniMax Code 中手动安装。收录约 28 个插件，覆盖直播控制、Token 用量统计、视频/图像编辑、CAD 模型查看、Git 历史可视化、番茄钟等。架构上插件运行于 Electron 宿主中，分展示层、Node 应用层与连接器/MCP 数据访问层，Agent 通过宿主 MCP 客户端通信。要求已安装 MiniMax Code。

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

- 约 28 个社区贡献插件，按 plugins/<用户名>/<插件id> 目录组织
- 四层架构：Electron 宿主管理、Chromium 展示层、Node.js 应用层、连接器与 MCP 访问
- 插件可接入 MCP 服务器与宿主 Connector，凭据由宿主托管
- 包含官方插件（Self-drive Route Planner、MiniMax Bot）

## 适用场景

- 为 MiniMax Code 桌面应用查找并安装现成插件
- 下载插件源码作为自己开发 MiniApp 的起点
- 通过 PR 向社区贡献自制的 MiniApp 插件

## 场景标签

 · 领域:AI Agent 插件生态

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L11: This repository is open to the community: anyone can contribute a MiniApp plugin by opening a pull request. MiniApp
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 82 --> 114
    line [84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 103, 104, 107, 108, 110, 111, 112]
```

2026-11-29 84 → 2026-12-28 112（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `038530d582b5` · [字段定义](../../DATASET.md)*
