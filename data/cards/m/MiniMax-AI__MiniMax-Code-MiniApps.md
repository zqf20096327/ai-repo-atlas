# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 101 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**为 MiniMax Code 桌面应用收集社区 MiniApp 插件的官方仓库**

MiniMax Code 桌面应用的官方社区插件仓库：收录以 MiniMax Plugin 形式打包的交互式 MiniApp，按作者目录组织，每个插件附源文件与使用说明，用户可下载后手动安装进 MiniMax Code，或以源码为起点开发自己的插件。仓库阐述 Agent OS 与 Human-in-the-Loop 产品理念，架构上由宿主管理、展示层（Chromium）、应用层（Node.js）与能力/数据访问四层协作，Agent 经宿主 MCP 客户端通信。收录直播控制、Token 用量看板、视频剪辑、CAD 查看器等数十个插件，部分标注为官方插件并要求特定版本。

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

- 按 plugins/<github-username>/<plugin-id>/ 组织的社区插件合集，欢迎 PR 贡献
- 四层架构：Electron 宿主管理、Chromium 展示、Node.js 应用层、Connector/MCP 能力访问
- 收录数十个 MiniApp，含直播控制、Token 用量看板、视频剪辑、CadQuery 查看器等
- 部分插件标注为官方插件，要求 MiniMax Code 3.1.2 或更高版本

## 适用场景

- 为 MiniMax Code 桌面应用查找并安装社区 MiniApp 插件
- 参考插件源码开发自己的 MiniMax 插件
- 用直播控制、视频剪辑、路线规划等垂直场景插件扩展 Agent 工作台

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: This repository is open to the community: anyone can contribute a MiniApp plugin by opening a pull request. MiniApp
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4742c3c43826` · [字段定义](../../DATASET.md)*
