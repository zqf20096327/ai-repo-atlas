# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 101 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的社区 MiniApp 插件官方集合仓库**

MiniMax Code 桌面应用的官方社区仓库，收录以 MiniMax Plugin 形式打包的交互式 MiniApp，按 `plugins/<github-username>/<plugin-id>/` 组织，开发者可通过 pull request 贡献插件；用户可下载插件并手动安装到 MiniMax Code，或以插件源码为起点开发自己的应用。收录约 29 个插件，涵盖直播控制台、Token 用量面板、视频/图像编辑、Git 提交图、番茄钟、占卜等，含官方插件 MiniMax Bot 与 Self-drive Route Planner。架构上 MiniApp 运行于 Electron 宿主，分展示层（Chromium）、应用层（Node.js）与能力/数据访问层，Agent 经宿主 MCP 客户端通信，凭据保留在宿主侧。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 29 个社区与官方插件按作者目录组织，可下载手动安装
- 四层架构：Electron 宿主、Chromium 展示层、Node.js 应用层、MCP/Connector 能力层
- Agent 通过宿主 MCP 客户端与 MiniApp 通信，凭据与控制留在宿主
- 产品立场为 Human-in-the-Loop，强调人在工作区中审阅、编辑、确认

## 适用场景

- 在 MiniMax Code 桌面应用中查找并安装社区 MiniApp 插件
- 下载插件源码作为开发自己 MiniApp 的起点
- 通过 PR 向社区贡献自己开发的插件

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L11: This repository is open to the community: anyone can contribute a MiniApp plugin by opening a pull request. MiniApp
> L13: Packages are organized by author under `plugins/<github-username>/<plugin-id>/`. You can download an app, install i

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 73 --> 102
    line [75, 77, 78, 79, 81, 83, 84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 100]
```

2026-11-17 75 → 2026-12-16 100（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5ffdaee8700d` · [字段定义](../../DATASET.md)*
