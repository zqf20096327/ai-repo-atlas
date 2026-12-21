# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 104 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**为 MiniMax Code 桌面端构建的社区 MiniApp 插件目录**

MiniMax Code 桌面应用的官方社区插件仓库：收录由开发者以 pull request 贡献的自包含 MiniApp 插件包，按 `plugins/<github-username>/<plugin-id>/` 组织，每个插件附带源文件与使用说明，可下载后手动安装进 MiniMax Code。插件经宿主的 Electron 页面托管、Node 应用层与 MCP/Connector 通道与 Agent 通信。收录应用覆盖直播控制台、Token 用量统计、视频编辑、CAD 查看、Bot 团队等场景，部分为官方插件且要求 MiniMax Code 3.1.2 以上版本。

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

- 社区可经由 pull request 贡献 MiniApp 插件
- 插件分四层架构运行：宿主管理、呈现层、Node 应用层、能力与数据访问
- 经宿主 MCP 客户端与 Agent 通信，凭据与控制保留在宿主侧
- 含官方插件（MiniMax Bot、Self-drive Route Planner），需 MiniMax Code 3.1.2+

## 适用场景

- 在 MiniMax Code 桌面端查找并安装社区插件
- 下载插件源码作为自己开发的起点
- 为直播、视频编辑、CAD 等工作流接入 Agent 辅助工具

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8b8a57485e00` · [字段定义](../../DATASET.md)*
