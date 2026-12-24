# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 108 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面端的社区 MiniApp 插件合集**

为 MiniMax Code 桌面应用提供官方社区插件仓库：MiniApp 以 MiniMax Plugin 形式打包，按 plugins/<github-username>/<plugin-id>/ 组织，任何开发者可通过 PR 贡献，下载后手动安装到 MiniMax Code 中使用，源码可作为二次开发的起点。插件运行于 Electron 宿主的四层架构（宿主管理、Chromium 呈现层、Node.js 应用层、能力与数据访问层），凭证与控制保留在宿主，业务逻辑归插件。收录约 29 个插件，含官方插件与社区贡献。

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

- 约 29 个插件按作者目录组织，PR 方式社区共建
- 四层架构：宿主管理、Chromium 呈现、Node.js 应用层、Connector/MCP 数据访问
- Agent 通过宿主 MCP 客户端与插件页面交互，凭证不出宿主
- 包含 MiniMax Bot、路线规划等官方插件，要求 MiniMax Code 3.1.2+

## 适用场景

- 为 MiniMax Code 桌面端安装直播控制、视频剪辑等插件
- 下载插件源码作为自己开发 MiniApp 的起点
- 用 PR 向社区贡献自己的 MiniApp 插件

## 场景标签

 · 领域:AI 桌面应用/插件生态

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L11: This repository is open to the community: anyone can contribute a MiniApp plugin by opening a pull request. MiniApp
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 77 --> 110
    line [79, 81, 83, 84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 103, 104, 107, 108]
```

2026-11-25 79 → 2026-12-24 108（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `feabfad4729c` · [字段定义](../../DATASET.md)*
