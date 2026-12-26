# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 111 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的社区 MiniApp 插件目录**

面向 MiniMax Code 桌面应用的官方社区插件仓库：插件以 MiniMax Plugin 形式打包，按作者目录组织，社区可通过 pull request 提交，用户下载后手动安装进 MiniMax Code。架构分四层（Electron 宿主、Chromium 展示层、Node.js 应用层、连接器/MCP 能力层），凭据与控制保留在宿主。收录约 30 个插件，含直播控制台、Token 用量看板、视频/图像编辑、3D 模型查看器、Bot 团队等，部分为官方插件且要求 MiniMax Code 3.1.2 及以上。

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

- 按 plugins/<github-username>/<plugin-id>/ 组织的社区插件包，含源码与使用说明
- 四层架构：Electron 宿主、Chromium 展示、Node.js 应用、Connector/MCP 能力接入
- 约 30 个插件覆盖直播控制、Token 用量、视频/图像编辑、CAD 查看等场景
- 强调 Human-in-the-Loop：Agent 执行、人可随时审查、编辑、确认

## 适用场景

- 为 MiniMax Code 桌面应用查找和安装社区插件
- 以现有插件源码为起点开发自己的 MiniApp 插件
- 在直播、看板、视频剪辑等专业工作流中接入 Agent 能力

## 场景标签

 · 领域:AI 应用生态/插件平台

## 证据(README 行号)

> L5: The official community repository for **MiniApps built for the MiniMax Code desktop app**. Discover useful tools, pl
> L43: MiniApps run inside the MiniMax Code desktop host through four cooperating layers:
> L45: - **Host management:** The host provides Electron page hosting, runtime services, plugin installation and publishin

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-MiniApps 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 81 --> 112
    line [83, 84, 86, 87, 88, 89, 93, 97, 98, 99, 100, 101, 103, 104, 107, 108, 110, 110]
```

2026-11-27 83 → 2026-12-26 110（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5ce6f96d415a` · [字段定义](../../DATASET.md)*
