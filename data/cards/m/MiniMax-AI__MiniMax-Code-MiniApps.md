# MiniMax-AI/MiniMax-Code-MiniApps

⭐ 107 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-MiniApps) · [官网](https://agent.minimax.io/docs/miniapp/overview) · 组织维护 · 中文 README

**MiniMax Code 桌面应用的官方 MiniApp 插件社区目录**

为 MiniMax Code 桌面应用收集社区贡献的 MiniApp 插件包：每个插件以 MiniMax Plugin 形式打包，按 `plugins/<github-username>/<plugin-id>/` 组织，附带源码与使用说明，可下载后手动安装进 MiniMax Code。README 给出 Agent OS 理念（Human-in-the-Loop、专业 IDE 框架）与四层架构说明（Electron 宿主、Chromium 展示层、Node.js 应用层、能力与数据接入），并列出约 28 个插件条目，部分为官方插件且要求 MiniMax Code 3.1.2+。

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

- 社区贡献的插件包按作者目录组织，含源码与使用说明
- 四层架构：宿主管理、Chromium 展示层、Node.js 应用层、能力与数据接入
- 插件通过宿主 MCP 客户端与 Agent 通信，凭据保留在宿主侧
- 部分插件标注为官方插件并要求 MiniMax Code 3.1.2+

## 适用场景

- 为 MiniMax Code 桌面应用查找并安装现成插件
- 下载插件源码作为自己开发 MiniApp 的起点
- 通过 pull request 向社区提交自制插件

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L11: This repository is open to the community: anyone can contribute a MiniApp plugin by opening a pull request. MiniApp
> L13: Packages are organized by author under `plugins/<github-username>/<plugin-id>/`. You can download an app, install i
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `548dd0972d5a` · [字段定义](../../DATASET.md)*
