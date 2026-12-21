# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 104 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的社区 MiniApp 插件聚合仓库**

为 MiniMax Code 桌面应用（Electron 宿主）收集社区贡献的 MiniApp 插件包：每个插件含源文件与使用说明，按 plugins/<github-username>/<plugin-id>/ 目录组织，可下载后手动安装到 MiniMax Code。插件运行在四层架构上（宿主管理、Chromium 展示层、Node.js 应用层、连接器/MCP 能力层），Agent 通过宿主 MCP 客户端通信，凭证与控制权保留在宿主。收录约 28 个插件，含官方与社区两类，部分要求 MiniMax Code 3.1.2+。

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

- 插件以 MCP 工具与宿主 Agent 通信，凭证保留在宿主层
- 覆盖直播控制、视频剪辑、CAD 模型查看、Token 用量监控等约 28 个插件
- 含官方插件（Self-drive Route Planner、MiniMax Bot）与社区贡献插件
- 提供 Human-in-the-Loop 的产品定位，强调人工审查与确认环节

## 适用场景

- 为 MiniMax Code 桌面应用查找并安装社区插件
- 下载插件源码作为开发自己插件的起点
- 通过 pull request 向社区贡献 MiniApp 插件

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:
> L50: The MiniMax Code Agent communicates through the host MCP client. Business requests and page data move between the p

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 76 --> 106
    line [78, 79, 81, 83, 84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 103, 104, 104]
```

2026-11-22 78 → 2026-12-21 104（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3df052a7bf56` · [字段定义](../../DATASET.md)*
