# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 88 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的社区 MiniApp 插件仓库**

MiniMax Code 桌面应用的官方社区仓库，收录以 MiniMax Plugin 形式打包的 MiniApp 插件包，按 plugins/<github-username>/<plugin-id>/ 目录组织，含源码与使用说明，可下载后在 MiniMax Code 中手动安装。产品理念为 Human-in-the-Loop 的 Agent OS：AI 通过宿主 MCP 客户端与插件通信，凭证与权限保留在宿主层，页面层不含宿主凭证。收录条目包括对话式多 Agent 协作群、Token 用量看板、视频/图像编辑、CAD 模型查看器等约 30 个插件，其中部分标注为官方插件。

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

- 按作者组织的社区插件包目录，含源码与安装说明
- 插件经宿主 MCP 客户端与 Agent 通信，凭证与权限由宿主管理
- 四层架构：Electron 宿主、Chromium 页面、Node.js 应用层、连接器/数据访问层
- 约 30 个插件涵盖 Agent 协作、编辑器、看板、代码库分析等

## 适用场景

- 为 MiniMax Code 桌面应用查找并安装社区 MiniApp
- 下载插件源码作为开发自己插件的起点
- 通过 pull request 向社区贡献 MiniApp 插件

## 场景标签

 · 领域:AI 应用插件生态/桌面工具

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:
> L50: The MiniMax Code Agent communicates through the host MCP client. Business requests and page data move between the p

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 71 --> 89
    line [72, 73, 74, 75, 77, 78, 79, 81, 83, 84, 86, 87, 88, 88]
```

2026-11-08 72 → 2026-12-08 88（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a8bdbca8755c` · [字段定义](../../DATASET.md)*
