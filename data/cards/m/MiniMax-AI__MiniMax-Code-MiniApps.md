# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 107 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的 MiniApp 社区插件目录**

MiniMax Code 桌面应用的官方社区仓库：开发者通过 Pull Request 贡献打包为 MiniMax Plugin 的交互式小程序，按 plugins/<github用户>/<插件id>/ 目录组织，包含源码与使用说明，可下载后手动安装进 MiniMax Code。仓库提出 Agent OS 与 Human-in-the-Loop 理念，说明宿主、渲染层、Node 应用层、能力/数据访问层四层架构，并提供约 29 个插件条目（直播控制、Token 用量看板、视频编辑、CAD 查看器等），部分标注为官方插件或要求 MiniMax Code 3.1.2+。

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

- 社区贡献的 MiniApp 插件目录，按作者目录结构组织并附源码
- 四层架构：Electron 宿主、Chromium 渲染、Node.js 应用层、Connector/MCP 能力接入
- 包含多个标注 Official plugin 的插件与多语言界面插件
- 插件通过宿主 MCP 客户端与 Agent 通信，凭证由宿主管理

## 适用场景

- 为 MiniMax Code 桌面应用查找并安装社区插件
- 以现有插件源码为起点开发自己的 MiniApp
- 用插件扩展直播、视频剪辑、项目管理等专业工作台

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 76 --> 109
    line [78, 79, 81, 83, 84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 103, 104, 107, 107]
```

2026-11-24 78 → 2026-12-23 107（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `450274526efd` · [字段定义](../../DATASET.md)*
